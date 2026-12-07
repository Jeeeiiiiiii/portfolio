---
title: "There is no one MLOps architecture: five designs and when each one wins"
date: 2026-12-07
excerpt: Every company draws its ML platform differently, and most of them are right. Part 0 of a series on MLOps architecture decisions - the five platform styles, who picks each, the migrations in both directions, and the example company the rest of the series designs for.
tags: [MLOps, Architecture, System Design, Design]
kind: design
---

*What you'll get: the five ways companies build ML platforms, which kind of company ends up with each and why, real migrations in both directions, and the example company I use for the rest of this series. These are design decisions drawn from what practitioners and engineering teams have published and from the tools' own documentation. I haven't built this platform. Where one of my lab projects tested a piece of it, I say exactly what it tested.*

**The series**
- **Part 0 — There is no one MLOps architecture** (this post)
- Part 1 — Orchestrating ML workflows: who owns the DAG
- Part 2 — Sharing GPUs between teams: Kueue, Volcano, KAI or Slurm
- Part 3 — A hundred petabytes of driving data: keep less, find it faster
- Part 4 — The model evaluation pipeline: release gates you can trust
- Part 5 — Training that survives broken GPUs
- Part 6 — Cutting GPU cost without slowing anyone down

## The problem, in plain words

Search "MLOps architecture" and you'll find a hundred diagrams that all look different. That's not because ninety-nine of them are wrong. An ML platform is shaped by things that have nothing to do with ML: how many platform engineers the company has, which cloud it already pays for, whether its data is tables or video, and whether a regulator will read the release notes.

So the useful skill isn't knowing one architecture. It's knowing **which forces push a company toward which design**, and being able to say what would make you change your mind.

## The five styles

| Style | What it is | Who usually picks it |
|---|---|---|
| **1. Fully managed** | SageMaker AI, Vertex AI, Azure ML | One cloud, few or no platform engineers, regulated teams that want the vendor's audit trail |
| **2. Lakehouse** | Databricks: Spark, Delta tables, Unity Catalog, managed MLflow, Model Serving | Companies where the data team is the centre of gravity and ML sits on top of governed tables |
| **3. Open source on Kubernetes** | Argo or Flyte or Metaflow, Kueue, KubeRay, MLflow, KServe | Companies with platform engineers, GPU-heavy or multimodal work, several clouds or their own servers |
| **4. HPC / Slurm** | Slurm on bare metal or a GPU cloud, increasingly Slurm running on Kubernetes (Slinky, CoreWeave SUNK, Nebius Soperator) | Research labs and teams training foundation models on hundreds or thousands of GPUs |
| **5. Hybrid** | A mix: managed batch with your own serving, Slurm training with Kubernetes serving, own servers for hot data and cloud for cold | Almost everyone past a certain size |

The honest headline from practitioners is that **teams rarely pick a platform on its merits. They use the one that comes with their cloud**, then add the same set of tools around it: Terraform, a CI system, an orchestrator, MLflow, Kubernetes and a monitoring stack.

## Migrations go both ways

The best evidence for "it depends" is that real companies have moved in opposite directions for good reasons:

| Move | Who | Why they said they moved |
|---|---|---|
| Own Kubernetes batch → **SageMaker** for training | Lyft (2025) | Running batch compute "was consuming engineering capacity better spent on ML platform capabilities". They **kept serving on Kubernetes** for cost and control. |
| SageMaker → **Ray on EKS** | Coinbase (2024 talk) | A code change took up to 2 hours to test (image rebuilds); on Ray it took about 5 seconds. About 20% lower instance cost. |
| Self-run Flyte → **managed** Flyte (Union.ai) | Woven by Toyota | Keeping the platform running had become the bottleneck. |
| Kubeflow → **Ray / KubeRay** | Reddit (2024 talk) | About 150 lines of boilerplate for a small component, and an image rebuild for every change. |
| Spark → **Ray Data** for ML data | Motional (2024) | No JVM, Python all the way, built-in fault tolerance. |
| Own batch queue → **Kueue** | Netflix (2026) | Kueue adds queues and quotas without replacing the Kubernetes scheduler. |

The pattern: teams move **toward managed** when engineering time is scarcer than money, and **toward open source on Kubernetes** when iteration speed, scale limits or the managed-instance premium start to hurt. I found no case of a team moving latency-critical serving *onto* a managed platform.

## How I decide: the forces

If you've done DevOps, most of these will feel familiar.

- **Platform headcount.** Self-running all of Kubeflow is the most regretted choice in practitioner threads. With fewer than about three platform engineers, use a managed platform or a managed version of the open-source tool (Union for Flyte, Anyscale for Ray, Outerbounds for Metaflow).
- **Shape of the data.** Tables and SQL favour a lakehouse. Video, lidar and images favour Python-native GPU pipelines (Ray, Flyte) next to a lakehouse that still holds the metadata.
- **GPU scale.** At a few dozen GPUs, a queue and quotas are enough. At hundreds, scheduling, fragmentation and failures become the job. At thousands of GPUs on one training run, researcher habits (often Slurm) decide.
- **Where the data already lives.** Moving a petabyte out of AWS costs roughly $20k over a dedicated link and $50–60k over the internet at list prices. Once is affordable; every epoch isn't. The cheapest GPU somewhere else stops being cheap.
- **Regulation and safety.** It changes *where* things run and how much evidence you keep more than which tools you use.

## The example company for this series

Advice without a context is a tool list. So every part of this series designs for one made-up but realistic company. I've chosen the numbers so they hold up when you multiply them out:

> **A mid-size autonomous-driving company.**
> - **Fleet:** 200 test vehicles with camera, lidar and radar, recording about 2 TB each per shift day. That's roughly **100 PB a year**.
> - **GPUs, about 500 across two sites:**
>   - **Colocation centre:** 16 servers of 8× H100 (128 GPUs) in four racks, about 160 kW, next to the depot where cars unload.
>   - **AWS:** a one-year reservation of 32 p5 instances (256 H100) for training, plus 16 servers of 8× L40S (128 GPUs) for evaluation, simulation and curation.
>   - **Link:** 2× 100 Gbps AWS Direct Connect between the two sites.
> - **People:** 40 ML engineers in five teams (perception, prediction, planning, simulation, data), a three-person safety and evaluation group, and **four platform engineers**.
> - **Releases:** a safety reviewer must be able to trace any model on the road back to its data and evidence.

For this company I'd choose **style 5, hybrid, built on style 3**:

```diagram
mlops-reference-platform
The reference platform across two sites. At the depot and colocation site, cars unload drive logs; a blurring and ingest step sends them over two 100 Gbps Direct Connect links into S3 in AWS. In AWS: immutable raw logs, a downsampled proxy tier, Iceberg tables in the Glue catalog, a vector index, curation and nightly evaluation on Ray using L40S GPUs, and the H100 training pool. At the colo: 128 H100s and a MinIO hot cache holding copies of the curated datasets they train on. Kueue runs on each site's Kubernetes cluster with team quotas. MLflow, the metric store and the signed release evidence live in AWS. Swimlanes show ownership: data team (ingest, Iceberg, Airflow), platform team (Kubernetes, Kueue, GPU health, cost), ML teams (flows, models), safety and evaluation group (scenarios, gates).
```

1. **Drive logs land in S3 and are never edited**, apart from audited deletions for privacy law. Everything after that is a pointer to them (Part 3).
2. **Curation picks the few percent worth training on**, using embeddings and models rather than hand-written rules. It runs in AWS, next to the data (Part 3).
3. **Every team submits ordinary Kubernetes jobs** to a queue with quotas and fair sharing (Part 2), wired together by a workflow tool (Part 1).
4. **Long training runs go to the colo when their dataset is already cached there**, otherwise to AWS. Data location decides, not which hardware is "already paid for", because both sites are prepaid.
5. **Training checkpoints often and survives node failures** without a human (Part 5).
6. **Each candidate model passes cheaper evaluations first**, the expensive simulation last, and a person signs the release (Part 4).
7. **Every GPU hour has an owner, a team and a price** (Part 6).

### Who runs what: four platform engineers can't run everything

The biggest risk in this design is the stack size, not any single tool. So the platform team runs only what's specific to GPUs and Kubernetes, and everything else is bought managed or owned by another team:

| Component | Owner | Run or buy |
|---|---|---|
| Airflow (ingest schedules) | Data team | **Buy**: Amazon MWAA |
| Iceberg tables, catalog, SQL | Data team | **Buy**: Glue catalog + Athena / EMR Serverless |
| Metaflow | Platform team | **Run**: a small service, or buy Outerbounds if the team is stretched |
| MLflow | Platform team | **Buy**: SageMaker managed MLflow |
| Kubernetes (EKS + the colo cluster), Kueue, KubeRay, GPU operator, health checks | Platform team | **Run**: this is the job |
| Metric store | Safety and evaluation group | An Iceberg table, not a new system |
| Colo hardware | Platform team + vendor | Support contract and remote hands; the team doesn't swap GPUs |
| On-call | Platform team, one person a week | Pages only for things automation can't fix (Part 5) |

### Security and data protection, in one paragraph

Driving video contains faces and licence plates, so it's personal data in many countries. Blurring runs at ingest, before any copy leaves the restricted raw bucket. Each team gets its own namespace and queue, and S3 access is scoped to its own prefixes (EKS Pod Identity in AWS, IAM Roles Anywhere from the colo). The Direct Connect link is encrypted. Argo, Metaflow and MLflow sit behind single sign-on. Release evidence is signed so a reviewer can trust it (Part 4). AWS's Well-Architected Machine Learning Lens lists ownership, traceability and security of data and models as design principles, which matches this list.

**Why not fully managed?** Five teams share about 500 GPUs across AWS and their own colo, run GPU-heavy video pipelines and need control over where data sits. **SageMaker HyperPod** is the closest managed answer, and I'd seriously consider it for the AWS side. Its task governance is built on Kueue (team quotas, lending and borrowing), and it handles node health checks and auto-resume. But a HyperPod cluster maps to one EKS cluster in AWS, so it can't include the colo. If the colo shrinks, HyperPod for the AWS side is the first change I'd make.

**Why not Slurm?** The training runs here are tens of GPUs, not thousands. Kubernetes also runs the simulation services, notebooks and model serving, so a second cluster type would be a second operating model for four people.

**When this design is wrong:**
- **5 ML engineers on one cloud:** I'd use SageMaker or Vertex and stop there.
- **5,000 GPUs on one pretraining run:** I'd give researchers Slurm, probably on Kubernetes.
- **Mostly tabular data and a strong data team:** I'd start from Databricks.

## FAQ

**Isn't Kubeflow the standard open-source MLOps platform?** It's still active and graduated in the CNCF in 2026. But the trend in practitioner threads is picking parts (Kubernetes + Kueue + KubeRay + Argo or Flyte) rather than installing the whole suite.

**Why not just say "it depends"?** Because interviewers and managers want to hear *on what*. Each part of this series ends with a table of conditions that would change my answer.

**Are these your real results?** No. This series is design. Where a lab project of mine tested a piece of it, I link it and say exactly what it tested:
- queue preemption on simulated GPUs;
- a model release gate for a tabular model;
- an idle-resource rule with OpenCost on a cluster with no GPUs.

## Why this matters

Picking the wrong style costs more than picking the wrong tool. A four-person platform team running a self-hosted everything-platform spends its year upgrading it. A 40-engineer company stuck on a single-cloud managed service pays a premium and waits on image rebuilds. Knowing which forces matter is how you avoid both.

## Links

- Lyft's move to SageMaker for training: https://infoq.com/news/2025/12/lyft-ml-platform/
- Coinbase, SageMaker to Ray on EKS: https://www.zenml.io/mlops-database/coinbase-ml-training-evolution-from-sagemaker-to-ray-migrating-ml-training-from-sagemaker-to-ray-on-kubernetes-for-faste
- Netflix moves batch to Kueue: https://infoq.com/news/2026/08/netflix-kueue-kubernetes-batch
- Reddit, Kubeflow to Ray: https://www.youtube.com/watch?v=XwrGk0SM6ls
- Motional's ML pipeline on Ray Data: https://motional.com/news/technically-speaking-scaling-3-key-phases-ml-pipeline
- AWS Well-Architected Machine Learning Lens, design principles: https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/well-architected-machine-learning-design-principles.html
- SageMaker HyperPod on EKS: https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-eks.html
- HyperPod task governance (built on Kueue): https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-eks-operate-console-ui-governance.html
- AWS Direct Connect pricing: https://aws.amazon.com/directconnect/pricing/
- Next: [Part 1 — Orchestrating ML workflows](/blog/ml-workflow-orchestration)
