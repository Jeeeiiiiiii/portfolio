---
title: "Training that survives broken GPUs"
date: 2026-12-07
excerpt: Part 5 of the MLOps architecture series. Large training runs lose a GPU every few hours; smaller ones hang silently overnight. How often to checkpoint, which health checks catch what, what actually restarts a failed job on Kubernetes, and the numbers Meta, ByteDance and Databricks published.
tags: [MLOps, Reliability, GPU, SRE, Design]
kind: design
---

*What you'll get: why published GPU failure rates disagree by 100x and how to design anyway, how to choose a checkpoint interval with a formula, the health checks big operators run, the actual chain of components that restarts a failed job on Kubernetes, and the targets I'd set. Design, not a build.*

**The series:** [Part 0 styles](/blog/mlops-architecture-styles) · [Part 1 orchestration](/blog/ml-workflow-orchestration) · [Part 2 GPU scheduling](/blog/gpu-workload-scheduling) · [Part 3 driving data](/blog/driving-data-at-scale) · [Part 4 evaluation](/blog/model-evaluation-pipeline) · **Part 5 reliability** · [Part 6 cost](/blog/gpu-compute-cost)

## The problem, in plain words

GPUs fail more often than servers you're used to, and a training job uses many at once. If any one fails, the whole job usually stops.

- **Meta, training Llama 3** on 16,384 GPUs for 54 days, had **419 unexpected interruptions**, about one every three hours. About half came from faulty GPUs and their memory. They still kept over 90% of the time productive.
- **Meta's research clusters**: a 1,024-GPU job was interrupted on average every ~8 hours; an 8-GPU job, every ~48 days.
- **Databricks** plans for 1% of GPUs failing per year.

Worse are the failures that don't crash. One r/mlops poster's 8-node fine-tune froze after 68 hours: no error, no timeout, `nvidia-smi` hung. The node had shown intermittent PCIe errors in its kernel log for weeks, and the basic health check (ping the host) never noticed.

### Why the published numbers disagree

Scale those figures to a 64-GPU job, assuming failures are independent and proportional to GPU count:

| Source | What it counts | 64-GPU job, time between interruptions |
|---|---|---|
| Meta research cluster | Every infrastructure interruption, older A100 fleet | ~6 days |
| Llama 3 | Every unexpected interruption, H100 fleet | ~1 month |
| Databricks planning rate | GPU hardware failures only | over a year |

They count different things. I design for the pessimistic end, about 6 days, and replace it with our own measured rate after a quarter. On this cluster there's a second source of interruptions too: **Kueue preempting borrowed work** (Part 2). The checkpoint maths has to use both.

## Why this is different from keeping web servers up

If you've run SRE for services, you know health checks, redundancy and SLOs. Training breaks the usual playbook:

- **There's no redundancy inside a job.** A web service loses one of ten pods and carries on. A training job loses one of 64 GPUs and stops.
- **Progress is state.** The fix for a failure is "go back to the last save". How far back decides how much you lose.
- **Hangs look like work.** During an NCCL hang (NCCL is the library GPUs use to exchange data), GPU utilisation reads close to 100% because the communication kernel spins. Utilisation-based checks, including Part 6's idle reaper, can't see it.
- **Bad hardware repeats.** Meta removed about 1.5% of nodes it called "lemons" and cut failures of large jobs from 14% to 4%.

## Checkpoint interval: use the formula

Checkpointing too often wastes time writing. Too rarely, and each failure throws away hours. The Young/Daly formula balances the two, and Meta's paper uses a version of it:

```text
best interval ≈ √(2 × training pause per checkpoint × mean time between interruptions)
```

With 6 days (8,640 minutes) between interruptions:
- **A 2-minute pause** gives √(2 × 2 × 8,640) ≈ 186 minutes: save about every 3 hours, and lose about 90 minutes of work per failure on average.
- **An asynchronous save that pauses training for under a second** gives about 15 minutes.

With asynchronous saves the pause stops being the limit. The real floor is how long the **background upload** takes. You can't start the next save before the last one is safely stored, and each save needs host memory about the size of the checkpoint shard. I'd use **30 minutes**. The cost curve is flat near the optimum: 15 vs 30 minutes changes average lost work by about 7 minutes per failure, and failures are days apart. And 30 minutes halves checkpoint traffic.

**At this job size, faster checkpoints aren't the biggest win.** At 1,000+ GPUs, where failures come hourly, they are. At 64 GPUs, one hang that goes unnoticed overnight costs more than a year of checkpoint pauses. **Detection and fast restart matter more here.**

**Checkpoints have to be valid.** PyTorch's distributed checkpoint writes its metadata file last, when the save finishes, so a directory without it is incomplete and must be ignored. Keep the last three checkpoints plus one a day.

**Where they go.**
- **AWS jobs** write to S3.
- **Colo jobs** write to the colo's MinIO, which replicates to S3 in the background. Writing straight to S3 from the colo would share the Direct Connect link with dataset copies.
- **Staggered start times** stop several jobs saving on the same half hour.

## Health checks: three stages

Databricks published the most complete version:

1. **Before any job:** burn-in, NVLink and network loopback tests, a single-node NCCL test, memory error counters, and NVIDIA's DCGM diagnostics (level 2 takes a couple of minutes).
2. **Continuously:** GPU error codes (XIDs), throttling, network port flaps, PCIe errors, temperature.
3. **On idle nodes:** multi-node NCCL tests across message sizes, because NCCL takes different code paths for different sizes.

One gotcha from Databricks: NCCL gives up on a broken network link within seconds to tens of seconds, depending on version, while PyTorch's watchdog waits around 10 minutes. A single long network flap killed one of their runs at hour 7 without tripping their alert, which counted flaps. Their lesson: **alert on total downtime, not number of flaps.**

## My design for the example company

Recap: jobs of 8 to 64 GPUs across a colo and AWS, Kueue from Part 2, four platform engineers. At this size, interruptions are days apart, not hours, and that changes what's worth building.

```diagram
training-reliability
Two parts. A node lifecycle state machine: new nodes join tainted (pending), pass DCGM diagnostics and an NCCL test to become healthy and labelled, can become suspect after a hardware signal or a second hang, then quarantined for deeper tests, then returned to service or replaced (cloud) or sent for vendor repair (colo). And a job timeline: a TrainJob runs on healthy nodes and saves an asynchronous checkpoint every 30 minutes. On a GPU error, the bad node is cordoned and JobSet restarts the job in place. If the restarted job cannot get all its pods running within 10 minutes, Kueue's waitForPodsReady evicts and requeues it, keeping its original place in the queue, and a small headroom pool filled with low-priority evaluation work makes room for it. On a hang with no hardware signal, per-rank stack and NCCL flight-recorder dumps are saved and the job restarts without cordoning. A job that fails twice at the same step stops and pages a person.
```

**Only healthy nodes take jobs.** New nodes join with a `gpu-health=pending` taint, so nothing schedules there. After DCGM diagnostics and an NCCL test pass, the taint is removed and the node is labelled healthy. The Kueue flavors select only healthy nodes. Kueue doesn't place pods itself; the labels and taints do. I'd use NVIDIA's open-source **NVSentinel** (health monitors, quarantine, drain and remediation) or **EKS node auto-repair** for this, not a home-made controller.

**Restarting a failed job is a chain of three components, not one:**
1. **JobSet restarts the job in place.** A Kubeflow TrainJob runs as a JobSet. When a pod fails, JobSet's `failurePolicy` recreates the whole set, up to `maxRestarts` (I'd set 3). Exit codes that mean "your code is broken" are marked to fail immediately rather than restart. During this, Kueue keeps the job admitted and its quota held.
2. **Kueue evicts and requeues only if the pods can't all start.** With `waitForPodsReady` on, a job whose pods aren't all running within a timeout is evicted and requeued with backoff. The defaults are a 30-minute timeout and endless retries; I'd set about 10 minutes and a retry limit. `requeuingStrategy.timestamp: Creation` keeps the job's original place in the queue.
3. **A small headroom pool makes room.** At 70% utilisation, eight free nodes in one network block can take hours to appear. So I keep about one node per block available, filled with low-priority evaluation work that a restarting job preempts. These are spares that don't sit idle.

**Two paths for two kinds of failure:**
- **Hardware signal** (an XID error, a failed health check): cordon *that* node, then restart. In the cloud, replace the instance. "For cloud GPUs we get a new instance at any sign of instability."
- **A hang with no hardware signal:** a progress alert (steps per second at zero for 10 minutes, counted from the first training step) says *that* the job is stuck, not *where*. Save every rank's stack and PyTorch's NCCL flight recorder (`TORCH_NCCL_TRACE_BUFFER_SIZE` with `TORCH_NCCL_DUMP_ON_TIMEOUT`), restart without cordoning, and record which ranks looked suspect. A node that shows up in two hangs within 30 days goes to quarantine. ByteDance's version of this compares stack traces across ranks: "prioritize rapid isolation, not precise localization."

**A circuit breaker on automation.** ByteDance found 17% of its restarts were people changing code or data. A job that fails twice at the same step, or with the same non-hardware error, stops and pages a person instead of burning GPUs in a loop. More than three restarts in a day also pages.

**Restart cost is part of reliability.** At this size, image pulls, NCCL start-up, loading the checkpoint and warming the data loader can take longer than the lost work. So: pre-pulled or lazily loaded images (SOCI on EKS, a registry mirror at the colo), and checkpoints read from the same site.

**Data stalls are a reliability metric too.** For video and lidar models, GPUs waiting on decoding and reads probably waste more GPU time than hardware faults. Track **data-loader wait time** next to steps per second, and decode on the GPU (NVIDIA DALI or the video decoder) where it helps.

**What I'm not building at this size:** in-memory checkpoints every step, dedicated warm-spare pools, or a custom straggler detector. ByteDance and Meta need those at thousands of GPUs. Here, the headroom pool and a 30-minute checkpoint lose on average 15 minutes of work per failure, days apart.

## Targets I'd set

| Target | Definition |
|---|---|
| **Effective training time** ≥ 95% for in-quota jobs | Productive time ÷ time since first admission. The initial queue wait is excluded; Part 2 tracks it separately. Borrowed jobs are reported apart, because they're preempted by design. |
| Time to detect a hang | ≤ 10 minutes, counted from the first training step |
| Time to resume | Failure to first new step: p50 ≤ 20 minutes, p95 ≤ 60 |
| Repeat failures | Jobs failed by a node that already failed one in the last 30 days: zero |
| Health-check accuracy | Under 1% of successful jobs flagged (Meta's target). Also tracked: jobs that fail in their first hour on a node that just passed its checks. |

## The answer changes when...

| Condition | I'd change |
|---|---|
| Jobs of 512+ GPUs | Pre-admission checks mandatory, faster checkpoints become the top lever, consider warm spares |
| 10,000+ GPUs | In-memory checkpoints every step, second-level detection, stack-trace hang analysis (the ByteDance/Meta tier) |
| Everything in one AWS region | SageMaker HyperPod: managed health checks, node replacement and auto-resume |
| Own hardware | Lemon tracking with the vendor's repair process, firmware and driver control |
| Data loading is the bottleneck | Profile first: prefetch, shard, cache on local NVMe. Only then consider GPUDirect Storage. |

## FAQ

**Should the scheduler or the training framework handle failures?** Both. The framework saves and restores state, and PyTorch's NCCL error handling tears down a broken process group. The platform detects, cordons, restarts and requeues.

**Isn't checkpointing just basic hygiene?** Writing checkpoints is. Choosing the interval from measured interruption rates, making them valid and restorable fast, and noticing silent hangs is the part most teams skip.

**What did your lab test?** My hybrid-training-platform lab has a checkpoint store and a training job designed to resume on another node. The node-failure scenario is written but not run yet. When it runs, I'll write it up as a build post.

## Why this matters

A 64-GPU job that hangs overnight unnoticed burns more than 500 GPU-hours doing nothing. Reliability for training isn't about uptime. It's about how much of the GPU time you pay for turns into a trained model.

## Links

- Meta, reliability of its research clusters (arXiv 2410.21680): https://arxiv.org/html/2410.21680v2
- Llama 3 failure breakdown (Tom's Hardware): https://www.tomshardware.com/tech-industry/artificial-intelligence/faulty-nvidia-h100-gpus-and-hbm3-memory-caused-half-of-the-failures-during-llama-3-training-one-failure-every-three-hours-for-metas-16384-gpu-training-cluster
- Databricks, keeping GPUs reliable: https://databricks.com/blog/how-we-keep-gpus-reliable-across-databricks-ai
- ByteRobust (ByteDance, SOSP 2025): https://arxiv.org/html/2509.16293v1
- PyTorch docs, distributed checkpoint: https://docs.pytorch.org/docs/2.15/distributed.checkpoint.html
- PyTorch docs, NCCL environment variables (flight recorder, error handling): https://docs.pytorch.org/docs/2.15/torch_nccl_environment_variables.html
- NCCL docs, environment variables (`NCCL_IB_TIMEOUT`): https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html
- JobSet docs, failure policy: https://jobset.sigs.k8s.io/docs/tasks/failure_policy/
- Kueue docs, waitForPodsReady: https://kueue.sigs.k8s.io/docs/tasks/manage/setup_wait_for_pods_ready/
- NVIDIA NVSentinel: https://github.com/NVIDIA/NVSentinel
- DCGM feature overview (diagnostics): https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/feature-overview.html
- r/mlops, "Do GPU nodes just... die sometimes?": https://www.reddit.com/r/mlops/comments/1ojnxj1/
- Next: [Part 6 — Cutting GPU cost](/blog/gpu-compute-cost)
