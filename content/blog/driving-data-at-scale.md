---
title: "A hundred petabytes of driving data: keep less, find it faster"
date: 2026-12-07
excerpt: Part 3 of the MLOps architecture series. Storing sensor logs is easy; paying for them, finding the useful few percent, and proving which data trained which model is not. How Waymo, Wayve, Motional and Zoox approach it, the numbers for a 200-car fleet, and the data platform I'd design.
tags: [MLOps, Data Engineering, Autonomous Driving, Design]
kind: design
---

*What you'll get: the volume and storage maths for a 200-car fleet, the decisions in a driving-data platform (log format, ingest, storage tiers, compute, curation, versioning, privacy), what AV companies have published about each, and my design. Design, not a build. I haven't worked at an AV company; this comes from their public talks and posts and from the tools' documentation.*

**The series:** [Part 0 styles](/blog/mlops-architecture-styles) · [Part 1 orchestration](/blog/ml-workflow-orchestration) · [Part 2 GPU scheduling](/blog/gpu-workload-scheduling) · **Part 3 driving data** · [Part 4 evaluation](/blog/model-evaluation-pipeline) · [Part 5 reliability](/blog/training-reliability) · [Part 6 cost](/blog/gpu-compute-cost)

## The problem, in plain words

A test car with cameras, lidar and radar records terabytes per shift. Almost all of it is boring: straight roads, stopped traffic, empty car parks. A 2022 Cruise figure, quoted by Google, put the useful share of busy city driving at **under 1%**. Cruise's robotaxi business has since shut down, but the point stands.

So the job isn't "store everything in fast storage". It's this:
- get the data off the cars;
- keep the raw copy at a price you can afford;
- find the rare useful moments (a cyclist cutting across, a police officer waving traffic through);
- label them;
- be able to say exactly which data trained which model.

The AV companies that have published on this describe the same loop. Waymo (2026) has a "Critic" model and rider feedback find interesting moments, "advanced auto-labelers" categorise them, the models retrain, and simulation checks the result. Wayve and Motional describe the same shape, and so does Applied Intuition, a vendor.

## First, the numbers

Interviewers always ask for these, so here are the assumptions:

| | |
|---|---|
| Fleet | 200 vehicles, ~250 shift days a year |
| Raw data per vehicle per day | ~2 TB compressed (real rigs: 1–5 TB) |
| Daily ingest | ~400 TB on a shift day, which is about **37 Gbps** sustained |
| Yearly | **~100 PB** |

Two consequences:
- **The link has to be big.** 37 Gbps needs several parallel transfer workers (one AWS DataSync task tops out around 10 Gbps) and the two 100 Gbps Direct Connect links from Part 0.
- **Storage is a budget line on the scale of the GPUs.** Keep 90 days of raw data in S3 Standard and it costs roughly $500k a month on its own. Retention windows are a finance decision, not just a technical one.

## Why this is different from a normal data pipeline

If you've built ETL, you know batch jobs, partitions and schemas. Sensor data adds:

- **The data is video and point clouds, not rows.** Processing it means decoding, running neural networks and computing embeddings, which is GPU work, not SQL.
- **The search is semantic.** "Find me unprotected left turns in rain" has no column to filter on. You search embeddings (lists of numbers that capture what's in a scene).
- **Sensors must line up.** Every camera frame has to be matched to the lidar sweep and car position at the same instant, using per-vehicle calibration that changes over time.
- **It contains people.** Faces and licence plates make it personal data in many countries.
- **Reproducibility is a safety question.** A reviewer may ask what data trained the model that's on the road.

## The decisions

| Decision | Options | What the evidence says |
|---|---|---|
| Log format on the car | MCAP, rosbag2, ASAM MDF4, proprietary | **MCAP** is the open default for robotics: compressed, indexed chunks let a job read one time window without the whole file. Its index section is optional in the spec, so require writers to produce it. |
| Getting data off the car | Swap drives at depots, depot upload, cellular for triggered clips only, filtering on the car | Physical offload still dominates. **AWS Snowball Edge is closed to new customers**; AWS points to DataSync (often over Direct Connect), its Data Transfer Terminal, or partners. |
| Raw storage | Object storage tiers; parallel filesystem for hot training data | Object storage is the system of record everywhere. **Zoox** keeps 30 PB hot on-prem after replacing an earlier Ceph setup that had outages, and nearly an exabyte cold in AWS. |
| Tables and catalog | Iceberg / Delta / Hudi; Lance; Glue, Polaris, Unity | **Iceberg** when several engines read the same tables; **Delta** on Databricks; **Lance** for random access to frames plus vector search. Lock-in has moved to the *catalog*, so choose that deliberately. |
| Processing compute | Spark, Ray Data, Daft, Beam | Python-native engines are taking the GPU and multimodal work: **Motional dropped Spark for Ray Data**, NVIDIA's Cosmos Curator runs on Ray. SQL engines keep the structured tables. |
| Curation | SQL rules, embedding search, model-driven selection, active learning | Moving from hand-written rules to models: Motional lets "the latest checkpoint" pick the data. |
| Versioning | Iceberg snapshots and tags, lakeFS, DVC | lakeFS bought DVC in November 2025. See "Versioning" below for the trap. |

### Ray vs Spark: what the argument is really about

Sceptics note most teams aren't at exabyte scale. Ray's co-creator agreed that giant ETL "is not a 'typical' Ray use case... Our bread and butter is ML workloads: training, inference, and unstructured data processing." The summary most people accepted: **Ray is better for unstructured data, Spark for structured data.** Motional's reason for dropping Spark was practical: "we can avoid introducing any dependency on JVM."

## My design for the example company

Recap: 200 vehicles, a colo next to the depot with 128 H100s, AWS with the rest, a data team of about eight, releases a safety reviewer must be able to trace.

```diagram
driving-data-platform
Cars record MCAP logs. At the depot, drives are offloaded at the colo. A blurring step removes faces and licence plates from camera streams; unblurred originals go only to a restricted bucket. DataSync workers send logs over two 100 Gbps Direct Connect links into S3 as immutable raw logs. Ray workers parse each MCAP, check quality (dropped frames, clock skew, calibration) and write rows to Iceberg tables in the Glue catalog; Spark or Athena handles SQL and table maintenance. The same pipeline writes a downsampled proxy tier (low-rate camera, thinned lidar, full pose and perception outputs) at about 5 percent of raw size. Ray Data on L40S GPUs computes embeddings into a vector index and runs auto-labelling. Engineers search by text or example, excluding held-out evaluation drives, and save a dataset as an Iceberg table of pointers with a named tag. Curated training shards are packed as WebDataset files, streamed from S3 in AWS and copied once per dataset version to a MinIO cache at the colo. Raw logs move from S3 Standard to Glacier Instant Retrieval after 14 days and to Deep Archive after 90; re-mining runs on the proxy tier and restores only selected clips.
```

1. **Cars record MCAP**, with the index written so jobs can read a time window without downloading the whole file.
2. **Blurring happens at ingest.** Faces and plates are removed from everything that leaves the restricted raw bucket. That includes copies sent to labelling vendors. Unblurred originals stay in the restricted bucket with audited access, because blurring can hurt some perception training.
3. **Depots offload at the colo, and DataSync sends logs over Direct Connect** into S3. Cellular carries only short clips flagged by on-car triggers, such as a hard brake or a driver taking over.
4. **Raw logs are append-only.** Nothing rewrites them, with one exception: audited deletions that privacy law requires. Each log is encrypted with its own key, so destroying the key deletes it. Incident and disengagement logs carry a legal hold so they never age out.
5. **Python workers (Ray) parse each MCAP and write Iceberg tables.** The tables hold time, place, weather, sensor health and calibration, plus a quality check: dropped frames, clock skew, calibration validity. Parsing MCAP is binary decoding, which is Python work, not SQL. **Spark or Athena** then does what SQL engines are good at: queries, compaction and snapshot cleanup. Iceberg's write-audit-publish pattern lets bad batches be checked before anyone sees them.
6. **A proxy tier is written at the same time**, at about 5% of raw size: low-rate camera frames, thinned lidar, and full position and perception outputs. **All re-mining runs on the proxy.**
7. **Ray Data on the L40S GPUs computes embeddings and auto-labels.** The embeddings go into a vector index, keyed by embedding-model version. At this fleet size that's hundreds of millions of clips a year, so it needs a real approximate-nearest-neighbour index (Lance or OpenSearch), not brute force.
8. **Engineers search by text or by example** ("more like this clip") and save the result as a dataset. Searches automatically exclude drives held out for evaluation (Part 4), so a model is never tested on the drives it trained on.
9. **Training shards are packed as WebDataset files** of a few hundred MB, with frames already decoded to images. Compressed video can't be read at random without decoding from the last keyframe. In AWS, jobs stream shards straight from S3. For the colo, each dataset version is copied **once** to a MinIO cache on NVMe, and only then can colo jobs train on it (Part 2).
10. **Raw logs step down the storage tiers:** S3 Standard for 14 days, while curation runs; Glacier Instant Retrieval until day 90; then Deep Archive. Raw data is restored only for clips a proxy query selected.

### Versioning: the trap in "snapshot ID = dataset version"

Iceberg snapshots look like free dataset versions, but routine cleanup **expires snapshots after 5 days by default**, and an expired snapshot can't be read anymore. A release's training data would vanish within a week. The fix is a **named tag** (`ds-perception-2026-12-07`). Tags are kept forever by default, and Iceberg's docs give "historical tags" as the use case. The training run records the tag.

Two more details:
- **A dataset is more than its pointer table.** It also includes the label version, the calibration version and the preprocessing code version. Tag all of them together, or record each one in the run. If you need one atomic commit across many tables, that's the real argument for lakeFS or Nessie.
- **Watch the catalog choice.** AWS's managed Iceberg service (S3 Tables) stops its automatic snapshot cleanup for the whole table once any user tag exists. So I'd keep dataset tables in the **Glue catalog** and run cleanup ourselves.

**Labels are versioned too.** Each label row records the taxonomy version and which vendor or model produced it. A taxonomy change creates new rows; it never overwrites old ones.

## What it costs (approximate US-East list prices; check the AWS calculator)

Steady state at the end of year one:

| Tier | Holds | Rough $/PB-month | Rough monthly cost |
|---|---|---|---|
| S3 Standard, raw | last 14 days, ~4 PB | ~$22k | ~$85k |
| Glacier Instant Retrieval, raw | days 15–90, ~20 PB | ~$4k | ~$80k |
| Deep Archive, raw | older, ~75 PB after year one | ~$1k | ~$75k, growing ~$100k a year |
| Standard-IA, proxy tier | ~5 PB | ~$12.5k | ~$65k |
| **Total** | | | **~$300k a month**, growing |

For scale, the GPUs from Part 0 cost very roughly $0.8–2M a month at 2026 rental and reservation prices. Storage is a real fraction of that, and it grows every year the archive does.

**Why not straight to Deep Archive, or keep raw hot for 90 days?** Keeping 90 days of raw in S3 Standard costs about three times more than the tiering above (~$530k vs ~$165k a month). Deep Archive restores take 12 to 48 hours, and AWS caps restores at **1–2 PB per day per account**. Re-scanning a year of raw data with a new model would mean 50 to 100 days of restores before any compute ran. The proxy tier solves both: re-mining is cheap and fast, and raw comes back only for clips you picked. Mind the minimum storage periods: 30 days for Standard-IA, 90 for Glacier, 180 for Deep Archive.

**Moving data out of AWS** costs about $20k per PB over Direct Connect and $50–60k per PB over the internet at volume. Copying a 100 TB curated dataset to the colo once costs about $2,000. Reading it across the link every epoch would cost that every epoch. That's why the colo has its own cache.

**Small files cost money.** Moving a billion objects into Deep Archive costs around $50k in transition requests alone. Small objects also hit minimum billable sizes in the colder tiers. Keep raw as MCAP files of reasonable size and training data as large shards.

## The answer changes when...

| Condition | I'd choose |
|---|---|
| A robotics start-up with under 50 vehicles | MCAP + Foxglove + S3 + Parquet and DuckDB. Spark or a lakehouse is overkill. |
| Mostly SQL over metadata, with heavy governance | Databricks or Iceberg + Trino/Athena |
| Training mainly on a GPU cloud or on-prem | Make that site's storage the hot tier and the cloud the archive (the Zoox pattern) |
| Raw objects change often, or teams want branches over files | lakeFS on top |
| The fleet drives only where privacy law is lighter | Still blur anything that goes to vendors; it's cheap insurance |

## What I'd measure

- Storage cost per vehicle-day, by tier.
- Time from "a car finished its shift" to "searchable".
- Share of raw data that ever gets used for training.
- Time to rebuild the exact dataset behind a released model.

## FAQ

**Why not filter everything on the car and save the storage?** You lose what you didn't know you needed. Zoox keeps nearly an exabyte cold in AWS. On-car triggers decide *what to upload first*, not what to delete.

**Is AWS's Autonomous Driving Data Framework a good starting point?** Its GitHub repo is archived and says it "contains known security issues". Read it for ideas, don't deploy it.

**Is Ray Data's Iceberg writer production-ready?** Its docs mark the write API as alpha. PyIceberg from Ray workers, or a Spark compaction job after the write, are the safer paths until it matures.

## Why this matters

At this scale, storage isn't cheap and engineers' time isn't either. A platform that answers "show me every unprotected left turn in rain from last month" in minutes, at a storage bill finance signed off, is the one that improves the model fastest.

## Links

- Waymo, "10 AI lessons" (2026): https://waymo.com/blog/2026/08/10ailessons/
- Motional's ML pipeline on Ray Data: https://motional.com/news/technically-speaking-scaling-3-key-phases-ml-pipeline
- Wayve, QCon London 2025 on searching petabytes of driving data: https://qconlondon.com/presentation/apr2025/how-unlock-insights-and-enable-discovery-within-petabytes-autonomous-driving
- Zoox storage (Blocks & Files): https://www.blocksandfiles.com/ai-ml/2025/07/01/quobyte-storage-powers-zoox-robotaxi-training/1607122
- Ray vs Spark on HN (Amazon compaction): https://news.ycombinator.com/item?id=41104288
- MCAP specification: https://mcap.dev/spec
- Iceberg docs, branching and tagging: https://iceberg.apache.org/docs/latest/branching/
- Iceberg docs, maintenance (snapshot expiry): https://iceberg.apache.org/docs/latest/maintenance/
- S3 Tables maintenance: https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html
- S3 storage classes and minimum durations: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html
- S3 archive retrieval options and limits: https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html
- Snowball Edge availability change: https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html
- Ray Data `write_iceberg`: https://docs.ray.io/en/latest/data/api/doc/ray.data.Dataset.write_iceberg.html
- lakeFS docs: https://docs.lakefs.io/
- Next: [Part 4 — The model evaluation pipeline](/blog/model-evaluation-pipeline)
