---
title: "Sharing GPUs between teams: Kueue, Volcano, KAI or Slurm"
date: 2026-12-07
excerpt: Part 2 of the MLOps architecture series. GPU scheduling is really four decisions people argue about as one - the base system, who admits and who places jobs, how GPUs are split, and how work crosses clusters. What Netflix, AI21 and the Slurm crowd chose, and what I'd choose.
tags: [MLOps, GPU, Kubernetes, Scheduling, Design]
kind: design
---

*What you'll get: the four separate decisions inside "GPU scheduling", the options for each, the Kubernetes vs Slurm argument told honestly, my pick for the example company with the settings that matter, and a lab result of mine that turned out to be about configuration. Design, not a build.*

**The series:** [Part 0 styles](/blog/mlops-architecture-styles) · [Part 1 orchestration](/blog/ml-workflow-orchestration) · **Part 2 GPU scheduling** · [Part 3 driving data](/blog/driving-data-at-scale) · [Part 4 evaluation](/blog/model-evaluation-pipeline) · [Part 5 reliability](/blog/training-reliability) · [Part 6 cost](/blog/gpu-compute-cost)

## The problem, in plain words

GPUs are the most expensive thing in the building, and there are never enough. Five teams want them in the same week. Without rules, the loudest team wins, someone keeps GPUs "just in case", and a big training job waits three days because the free GPUs are scattered across machines.

Before a scheduler, AI21 negotiated GPUs in a Slack channel. After moving to Kueue they reported manual interventions going from 20 a week to zero, and the average wait for large jobs from 72 hours to 12.

## Why this is different from scheduling web apps

If you know Kubernetes, you know requests, limits and the scheduler. GPU work breaks three assumptions:

- **Jobs need all-or-nothing placement.** A training job on 16 GPUs across 2 machines is useless with 15. Placing pods one at a time can leave half a job holding GPUs while it waits for the rest. Avoiding that is **gang scheduling**.
- **Free capacity can be useless.** "8 free GPUs" spread 1+1+4+2 across four machines can't run one 8-GPU job. That's **fragmentation**.
- **The cluster is always full.** A highly upvoted r/kubernetes comment put it as: "Slurm assumes limited resources and an infinite workload ... Kubernetes assumes infinite resources and finite workloads."

## It's four decisions, not one

1. **The base system:** Slurm, Kubernetes, or Slurm running on Kubernetes.
2. **On Kubernetes, who admits and who places:** Kueue decides *whether* a whole job may start (quotas, borrowing, preemption). It leaves binding pods to nodes to the normal Kubernetes scheduler, though with topology-aware scheduling it does choose the rack or block first. Volcano, NVIDIA KAI and YuniKorn *replace* the scheduler and place pods themselves.
3. **How GPUs are split:** whole GPUs, MIG (hardware partitions), time-slicing, MPS, or software fractions.
4. **Across clusters:** MultiKueue, SkyPilot, or routing you write yourself.

### 1. Kubernetes or Slurm?

The most honest line in the whole debate came from the author of SkyPilot, who sells a tool that sits above both. ML teams, he said, "are being moved to K8s not because they chose to, but because their platform/infra teams are standardizing on it company-wide... maintaining a separate Slurm cluster becomes a tough sell, even if Slurm is objectively a better fit."

HPC engineers push back with features Kubernetes still lacks out of the box: MPI and PMIx integration, backfill, topology-aware placement, exclusive nodes, and a shared POSIX filesystem. "My sbatch file requests N GPUs across M nodes and then runs pytorch is just about the simplest thing you can use slurm for."

Where the labs ended up: **Slurm's interface on a Kubernetes control plane.** Character.ai built Slonk, CoreWeave runs SUNK, Nebius runs Soperator, and NVIDIA (which bought Slurm's company, SchedMD, in December 2025) backs Slinky. AWS's HyperPod offers both.

One terminology trap: in Slurm's documentation, "gang scheduling" means time-sharing nodes between jobs. In Kubernetes it means all-or-nothing placement.

### 2. Kueue, Volcano, KAI or YuniKorn?

| | Kueue | Volcano | KAI (open-source Run:ai) | YuniKorn |
|---|---|---|---|---|
| Replaces kube-scheduler? | **No**: admits whole jobs; with topology-aware scheduling it also picks the topology block | Yes | Yes | Yes |
| Strengths | Quotas, borrowing, fair sharing, topology-aware scheduling, multi-cluster (MultiKueue, beta) | Most features: gang, MPI, network topology | GPU fractions, hierarchical queues, fair share out of the box | Big-data heritage |
| Weak spots | Defaults need deliberate configuration; tuning at scale | A second scheduler to run | No multi-cluster queue; no vendor support in the community edition | Little recent GPU adoption evidence |
| Who chose it publicly | Netflix (2026), AI21 (2026), Spotify | Big-data and AI shops, strong in China | NVIDIA DGX-style enterprises | — |

**Netflix** replaced its own batch queue, used for millions of workloads, with Kueue. The reason it gave was that Kueue doesn't replace the scheduler, whereas Volcano or YuniKorn "could fragment job placement". It had to raise Kueue's API rate limits well above the defaults. **AI21** tried YuniKorn and Volcano, and said that for simplicity and integration "Kueue won".

**NVIDIA open-sourced the whole Run:ai platform in October 2026**, not just the KAI scheduler. It still has no queue that spans clusters.

### 3. How to split a GPU

Practitioners decide by **trust boundary**, and NVIDIA's GPU Operator docs back the distinction: time-slicing gives "no memory or fault-isolation", MIG isolates at the hardware level.

- **Same team, development:** time-slicing. Easy, but one bad CUDA call can crash everyone on that GPU.
- **Trusted workloads that need real concurrency:** MPS.
- **Different teams:** MIG. Real isolation, fixed slice sizes, newer GPUs only. Each slice size is its own resource name (for example `nvidia.com/mig-1g.10gb`), so each needs its own quota. Changing the layout means draining the GPU first.

"The one mistake I keep seeing: defaulting to time-slicing everywhere because it is easiest... until one team's CUDA error takes down three other teams' services."

## My pick for the example company

Recap from Part 0:
- **Colo:** 128 H100s.
- **AWS:** 256 reserved H100s, plus 128 L40S for evaluation and curation.
- **Link and data:** 2× 100 Gbps Direct Connect between them; the data lives in S3, and the colo keeps a cache of curated datasets.
- **Workload:** five teams with jobs mostly 8 to 64 GPUs, plus notebooks.

```diagram
gpu-scheduling
Two Kubernetes clusters, each running Kueue. AWS cluster: H100 training flavor, L40S evaluation and curation flavor, and a small MIG pool for notebooks. Colo cluster: H100 training flavor and a MinIO cache of curated datasets. Each of five teams has a ClusterQueue with a guaranteed GPU quota in a shared cohort, with lending and borrowing limits. Teams can reclaim lent GPUs at any time. Opportunistic work such as nightly evaluation runs in a low priority class and is preempted first. A routing step in the workflow sends a training job to the colo queue only if its dataset version is already cached there; otherwise it goes to AWS. Topology-aware scheduling keeps multi-node jobs inside one rack or network block. A later version adds a MultiKueue manager in AWS with the Incremental dispatcher once both sites hold the same datasets.
```

1. **Each team gets a guaranteed GPU quota** (a ClusterQueue per team, all in one cohort), so nobody negotiates in Slack. Quotas are per GPU type: H100 for training, L40S for evaluation and curation.
2. **Idle quota is lent to other teams.** Lending limits stop one team from draining another.
3. **Owners can always take their GPUs back.** Kueue's defaults don't allow this: `reclaimWithinCohort` and `withinClusterQueue` both default to `Never`. I'd set `reclaimWithinCohort: Any` and `withinClusterQueue: LowerPriority`.
4. **Opportunistic work gets its own low priority class.** Nightly evaluation and curation run there to soak up idle GPUs, which is AI21's "preemptible borrowing lane". They're the first to go when anyone needs the capacity.
5. **Whole jobs are admitted or not at all.** Training jobs are TrainJobs and RayJobs (Part 1), never loose pods.
6. **Topology-aware scheduling keeps a multi-node job inside one rack or network block.** Kueue picks the block and pins the pods there; kube-scheduler binds them. AI21 cut fragmentation from 15% to 8% this way. It needs topology labels on every node: AWS publishes them for EC2 instances, and at the colo you maintain them yourself.
7. **Data location decides the site.** Kueue can't see where data is, so this is a routing step in the workflow, not a scheduler feature. A training job goes to the colo queue only if its dataset version is already cached there (Part 3). Everything that reads raw data runs in AWS.
8. **Version 1 is two independent Kueue clusters with that explicit routing.** MultiKueue comes later, once both sites routinely hold the same datasets. Two details from its docs matter. Its default dispatcher sends the job to *every* worker cluster and whichever admits it first wins, so preferring one site needs the **Incremental** dispatcher. And the manager cluster is a separate failure domain: if the link drops, each site must still run its own queue.

### A lab result that turned out to be about configuration

In my hybrid-training-platform lab I ran the same contention story under Kueue and KAI on simulated GPUs (kind plus NVIDIA's fake GPU operator). Team A ran one job inside its quota and one on borrowed GPUs; then team B asked for its GPUs back.

**With both of team A's jobs at the same priority, Kueue evicted the in-quota job, not the borrowing one** (one run). KAI evicted the borrower. That looked like a Kueue weakness until I read the preemption docs. Kueue tracks borrowing per queue, not per job. It picks the *queue* that's borrowing correctly, but then chooses which of that queue's jobs to evict by priority and admission time. With equal priorities, it took the in-quota job.

So the fix is step 4: put opportunistic work in its own lower priority class. The real lesson: Kueue's behaviour is precise, and its defaults need deliberate configuration. Simulated GPUs prove the scheduling logic, not GPU performance.

**Why Kueue over KAI?**
- **Quotas per GPU type.** Kueue does this today.
- **A path to one queue across sites.** MultiKueue exists; KAI has no multi-cluster queue.
- **It leaves the scheduler alone**, which is the reason Netflix gave.
- **What I'd give up:** KAI's fractional GPUs. The notebooks get MIG instead.

**Why not Volcano?** Its pod-level gang and MPI features matter most for very large multi-node runs, which this company doesn't have.

**Why not Slurm?** Covered in Part 0: the jobs are small enough, and Kubernetes already runs everything else.

## The answer changes when...

| Condition | I'd choose |
|---|---|
| Users are HPC researchers doing multi-node pretraining on a fixed reserved cluster | Slurm, or Slurm on Kubernetes if infra wants Kubernetes operations |
| Many small GPU users (notebooks, 7B models, LoRA fine-tunes) | KAI or HAMi for fractional GPUs, MIG where isolation matters |
| Pod-level gang and network topology matter more than integration | Volcano or KAI |
| H100s are scarce on demand in the cloud | On GKE: Kueue with ProvisioningRequest (Dynamic Workload Scheduler). On EKS: Capacity Blocks through Karpenter, with a Kueue flavor per reservation. |
| Both sites hold the same data | MultiKueue with the Incremental dispatcher |
| Everything is in one AWS account and region | SageMaker HyperPod task governance (Kueue underneath, managed) |
| One small team, one cluster | Priority classes and namespace quotas. No queueing system yet. |

## What I'd measure

- Queue wait at the 50th and 95th percentile, per priority.
- Allocated GPU-hours vs hours the GPUs were actually busy (from DCGM).
- Fragmentation: GPUs free but unusable for the largest waiting job.
- Preemptions that hit in-quota, non-opportunistic work (should be zero).

## FAQ

**Is MultiKueue production-ready?** It's beta, enabled by default since Kueue 0.9, and hardened in recent releases. I'd start with two independent clusters and add it when the data is in both places.

**What stops a half-started job holding GPUs forever?** Kueue's `waitForPodsReady`: if a job's pods aren't all running within a timeout, Kueue evicts and requeues it. Part 5 covers the settings.

**What about Meta's global scheduler?** Meta built MAST to schedule across regions. That's a custom build at a scale nobody else in this series has.

## Why this matters

GPUs that are allocated but idle, or free but fragmented, cost the same as busy ones. A scheduler with quotas and borrowing turns "who shouts loudest" into a rule. AI21's numbers show what that's worth: no more manual juggling, and big jobs starting days sooner.

## Links

- AI21 on running its GPU fleet with Kueue: https://www.ai21.com/blog/how-ai21-manages-its-gpu-fleet-with-kueue/
- Netflix moves batch to Kueue: https://infoq.com/news/2026/08/netflix-kueue-kubernetes-batch
- Kueue docs, preemption: https://kueue.sigs.k8s.io/docs/concepts/preemption/
- Kueue docs, ClusterQueue (reclaim and borrowing settings): https://kueue.sigs.k8s.io/docs/concepts/cluster_queue/
- Kueue docs, topology-aware scheduling: https://kueue.sigs.k8s.io/docs/concepts/topology_aware_scheduling/
- Kueue docs, MultiKueue: https://kueue.sigs.k8s.io/docs/concepts/multikueue/
- NVIDIA GPU Operator, GPU sharing: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html
- EKS, ML node pools and Capacity Blocks with Karpenter: https://docs.aws.amazon.com/eks/latest/userguide/ml-node-pools.html
- r/kubernetes, "Migrating from Slurm to Kubernetes": https://www.reddit.com/r/kubernetes/comments/1r202tx/
- r/HPC, "Do you think Kubernetes will replace job schedulers?": https://www.reddit.com/r/HPC/comments/1txpplo/
- r/mlops on MIG vs MPS vs time-slicing: https://www.reddit.com/r/mlops/comments/1uw4rtn/
- NVIDIA open-sources Run:ai: https://developer.nvidia.com/blog/nvidia-runai-is-now-open-source-as-part-of-nvidia-dsx-ai-factory-platform/
- Character.ai's Slonk: https://blog.character.ai/slonk/
- Next: [Part 3 — A hundred petabytes of driving data](/blog/driving-data-at-scale)
