---
title: "Orchestrating ML workflows: deciding who owns the DAG"
date: 2026-12-07
excerpt: Airflow, Argo, Flyte, Metaflow, Kubeflow, Ray or a managed pipeline service. Part 1 of the MLOps architecture series - the real decision is which layer owns the workflow and who writes it, and the answer changes with team shape.
tags: [MLOps, Orchestration, Kubernetes, Design]
kind: design
---

*What you'll get: the five kinds of workflow tool, what practitioners say about each, the one I'd pick for the series' example company and why, how a GPU step actually reaches a GPU, and the conditions that would change my answer. Design, not a build.*

**The series:** [Part 0 styles](/blog/mlops-architecture-styles) · **Part 1 orchestration** · [Part 2 GPU scheduling](/blog/gpu-workload-scheduling) · [Part 3 driving data](/blog/driving-data-at-scale) · [Part 4 evaluation](/blog/model-evaluation-pipeline) · [Part 5 reliability](/blog/training-reliability) · [Part 6 cost](/blog/gpu-compute-cost)

## The problem, in plain words

A model doesn't come from one script. It comes from a chain: pick the data, process it, train, evaluate, register. Each step needs different hardware, takes minutes or days, and can fail halfway. Something has to run that chain, retry what broke, and remember what ran on what. That something is the **orchestrator**, and the chain is a **DAG** (a directed acyclic graph: steps with arrows between them, no loops).

People argue about this as "which DAG tool is best". The decision that matters is **which layer owns the workflow, and who writes it**: the data team, the ML engineers, or the platform team.

## Why this is different from CI/CD

If you run Jenkins or GitHub Actions, you already know DAGs, retries and artifacts. ML adds:

- **Steps need GPUs, not just CPUs**, and have to queue for them (Part 2).
- **Steps are long.** A training step can run for days, so "restart the whole pipeline" isn't acceptable.
- **The outputs are data, not builds.** You need to know which dataset version and which code made a model.
- **The authors are ML engineers**, who want to write Python, not YAML.

## The five kinds of orchestrator

| Kind | Examples | Who owns it | Strength | Weak spot |
|---|---|---|---|---|
| Data orchestrator that also runs ML | Airflow 3, Dagster, Prefect | Data team | Already there; huge ecosystem | No GPU or artifact semantics; slow local loop |
| ML-native Python workflows | Metaflow, Flyte 2, ZenML | ML engineers | Write Python, run it at scale, artifacts versioned | Thinner ecosystem for ETL |
| Kubernetes-native DAG engine | Argo Workflows (+ Hera for Python), Kubeflow Pipelines on top | Platform team | Each step is a pod; fits GitOps | YAML-first; ML engineers rarely write it directly |
| Distributed compute that ends up orchestrating | Ray (Jobs, Data, Train) on KubeRay | ML engineers | One Python program across many machines | Not a queue, not a scheduler, not cron |
| Managed pipeline service | SageMaker Pipelines, Vertex AI Pipelines, Databricks Workflows | The cloud | No control plane; IAM and lineage built in | Lock-in, awkward local runs, service limits |

### What practitioners say

- **Airflow** is everywhere because the data team already runs it. A 6-engineer team with 350 DAGs said "maintaining the infra around it eats more time than writing actual pipelines". Replies pointed out that Airflow 3 scales DAG parsing horizontally and that slow parsing is often heavy imports at the top of DAG files. Self-inflicted, in other words.
- **Kubeflow**: "the Kubeflow experience needs a lot of work", said by a Kubeflow steering committee member. Reddit left it for Ray. A small date-math component took about 150 lines of argument parsing, YAML and Dockerfile, and every change meant an image rebuild. That was the older component style. KFP v2's lightweight Python components install packages at run time and avoid most rebuilds.
- **Metaflow**: a biotech team has run it for four years for thousands of protein-model jobs. Its maintainer says that for pure ETL, Dagster is a better choice.
- **Flyte** is what the closest peers use: Woven by Toyota (on managed Union.ai) and Wayve both run it.
- **The current trend**: "There isn't really a de facto stack. Most teams build composable platforms: Kubernetes + Kueue + KubeRay + Argo/Flyte."
- **Be careful with tool recommendations on r/mlops**: in one thread a commenter asked why the replies "feel like llms talking to each other". Vendor posts are common.

### Things that changed in 2026

- **Prefect is acquiring Dagster** (announced July 2026). Two of the main Airflow alternatives now share an owner and a roadmap.
- **Flyte 2 is out** (August 2026), a ground-up rewrite. Flyte 1 gets security patches only, through the end of 2026.
- **Argo Workflows 4.0** removed its Python SDK (use **Hera**) and some workflow fields, so check tool compatibility before upgrading.
- **Kubeflow graduated** in the CNCF (August 2026). Its training API is now **Trainer v2's `TrainJob`**, which replaces `PyTorchJob`.

## My pick for the example company

Recap: an autonomous-driving company, 40 ML engineers in five teams, four platform engineers, about 500 GPUs on Kubernetes across AWS and a colo, data pipelines that are mostly video and lidar.

```diagram
ml-orchestration
Three layers, each owning one thing. Airflow on Amazon MWAA, run by the data team, owns schedules: when a new batch of drive logs is ingested, it triggers a Metaflow flow through Argo Events. Metaflow, written by ML engineers in Python, owns the ML workflow: curate, train, evaluate, register. Its flows are deployed as Argo WorkflowTemplates in the AWS cluster, and light steps run as pods there. GPU-heavy steps don't run inside Argo: they create a Kubeflow TrainJob (multi-node training) or a RayJob (curation, batch evaluation) labelled with the team's Kueue queue, then wait for it. Kueue admits each one as a whole on the AWS or colo cluster. Every step reports to MLflow, and OpenLineage events go to one lineage store.
```

1. **Airflow keeps owning schedules.** The data team already runs it (on Amazon MWAA) for ingestion. Its job ends at "new data is ready". It triggers the ML flow and never runs GPU steps.
2. **ML engineers write Metaflow flows in plain Python.** They run a flow locally first. Metaflow uploads the code with each run, so only a dependency change needs a new image.
3. **Flows are deployed to Argo Workflows** (`argo-workflows create` produces a WorkflowTemplate, a snapshot of that code version). Light steps such as data checks and registration run as ordinary pods.
4. **GPU-heavy steps hand off to proper job types:**
   - **Multi-node training:** the step creates a Kubeflow **TrainJob**, which Kueue admits as a whole.
   - **Curation and batch evaluation over millions of frames:** the step creates a **RayJob**.
   - In both cases the Metaflow step waits for the job and reads its result.

   This matters because Kueue sees each Argo pod as a separate job. Its own docs recommend Job, JobSet, TrainJob or RayJob for anything that must start together.
5. **Every job carries its team's queue label**, so quotas and fair sharing come from Kueue (Part 2), not from the workflow tool.
6. **Everything reports lineage**: MLflow for runs and models, OpenLineage events for data.

**Why not one orchestrator for everything?** "One orchestrator only" is good advice, and Reddit's pain came from stacking Airflow on top of Kubeflow. But here the two layers have different owners and different jobs. Airflow says *when*, Metaflow says *what*, and the hand-off is a single trigger, not a nested pipeline.

**Why Metaflow over Flyte 2?** Flyte is the stronger platform for typed, cached, multi-tenant pipelines, and the closest AV peers use it. Two things decide it for me today. Flyte 2 is a fresh rewrite (GA in August 2026), and Flyte 1 reaches end of life within weeks. A four-person team shouldn't adopt a rewrite in its first months unless it buys managed Union.ai, and that's a sound choice too. I'd revisit in a year.

**Why not Kubeflow Pipelines?** It would work, and KFP v2's lightweight components fixed most of the rebuild pain. Metaflow wins on the local-first loop and the plain-Python feel for 40 ML engineers. KFP's UI and lineage are its edge.

**Why not Ray for everything?** Ray has no cron, no quotas and no lineage. Spotify added Kueue on top of Ray because partly-started Ray clusters held idle GPUs.

## What the platform team runs for this

Not "Metaflow's small service". The real list:
- the Metaflow metadata service and UI, with a Postgres database and an S3 datastore;
- Argo Workflows and Argo Events;
- the Kubeflow Trainer and KubeRay operators;
- base images with a registry mirror at the colo;
- one namespace and queue per team;
- a starter flow template.

Airflow and MLflow are bought managed (Part 0).

## The answer changes when...

| Condition | I'd choose |
|---|---|
| ML is a few retraining DAGs and the data team already runs Airflow | Airflow 3 with KubernetesPodOperator for GPU steps. No second tool. |
| A platform team owns everything and already runs Argo CD | Argo Workflows + Hera directly |
| One cloud, no platform engineers, regulated | The managed pipeline service, accepting lock-in for IAM and audit |
| The team would rather buy than run | Managed Flyte (Union.ai) or managed Metaflow (Outerbounds) |
| The bottleneck is distributed compute (recommenders, RL, LLM post-training) | Ray-first, with Kueue on top |
| Long-running agent or "until it converges" workflows | Durable-execution tools (Prefect, Flyte 2, Ray), not cron DAGs |

## What I'd measure

- Time from a code change to a running step (Coinbase's 2 hours vs 5 seconds is the number that matters).
- Share of failed runs that resume from the failed step instead of starting over.
- Platform engineer hours per month spent on the orchestration layer.

## FAQ

**Isn't two orchestrators more to run?** Yes. Airflow is managed and already exists for data. The real addition is Metaflow plus Argo, and the platform team runs Argo anyway.

**Why not SageMaker Pipelines?** The company trains across AWS and a colo. A cloud-only pipeline service covers half the hardware.

**Which Argo version?** Pin Metaflow and Argo versions together and test upgrades. Argo 4.0 removed some workflow fields that older integrations used.

## Why this matters

The orchestrator decides how fast an ML engineer can try an idea. A two-hour loop means a handful of experiments a day. A five-second loop means dozens. That's the difference between a platform people use and one they work around.

## Links

- r/mlops, "Airflow is becoming our biggest bottleneck": https://www.reddit.com/r/mlops/comments/1uf584g/
- r/mlops, "Why is building ML pipelines still so painful in 2025?": https://www.reddit.com/r/mlops/comments/1na6osk/
- Reddit's move from Kubeflow to Ray: https://www.youtube.com/watch?v=XwrGk0SM6ls
- Metaflow on HN (maintainer and users): https://news.ycombinator.com/item?id=44586530
- Metaflow docs, scheduling with Argo Workflows: https://docs.metaflow.org/production/scheduling-metaflow-flows/scheduling-with-argo-workflows
- Kueue docs, Argo Workflows (per-pod workloads): https://kueue.sigs.k8s.io/docs/tasks/run/external_workloads/argo_workflow/
- Kueue docs, TrainJob: https://kueue.sigs.k8s.io/docs/tasks/run/trainjobs/
- Kueue docs, RayJob: https://kueue.sigs.k8s.io/docs/tasks/run/rayjobs/
- Argo Workflows 4.0 upgrade notes: https://argo-workflows.readthedocs.io/en/release-4.0/upgrading/
- Prefect acquires Dagster: https://www.prefect.io/prefect-acquires-dagster
- Flyte 1 vs Flyte 2: https://flyte.org/flyte1-vs-flyte2
- Next: [Part 2 — Sharing GPUs between teams](/blog/gpu-workload-scheduling)
