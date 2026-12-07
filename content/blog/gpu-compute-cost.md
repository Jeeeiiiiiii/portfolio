---
title: "Cutting GPU cost without slowing anyone down"
date: 2026-12-07
excerpt: Part 6 of the MLOps architecture series. The hourly price is the lever everyone looks at. Utilisation, the right GPU for each job, commitments sized to measured demand, and visibility usually matter more - and 2026's rising GPU prices changed the own-versus-rent maths.
tags: [MLOps, FinOps, GPU, Cost, Design]
kind: design
---

*What you'll get: the levers for GPU cost (how you buy, which GPU, how busy it is, who sees the bill, where the data sits), real 2026 prices, what practitioners say actually works, and the cost design I'd use. Design, not a build. My Model Hosting lab tested an idle rule and OpenCost on a cluster with no GPUs; I say below what that does and doesn't show.*

**The series:** [Part 0 styles](/blog/mlops-architecture-styles) · [Part 1 orchestration](/blog/ml-workflow-orchestration) · [Part 2 GPU scheduling](/blog/gpu-workload-scheduling) · [Part 3 driving data](/blog/driving-data-at-scale) · [Part 4 evaluation](/blog/model-evaluation-pipeline) · [Part 5 reliability](/blog/training-reliability) · **Part 6 cost**

## The problem, in plain words

GPUs are expensive, and most organisations don't use the ones they have. Researchers keep GPUs reserved "just in case" because giving them back means waiting to get them again. Jobs ask for 8 GPUs and use 3. Development notebooks hold a whole GPU overnight.

The first instinct is to find a cheaper hourly price. The top answer in an r/FinOps thread on AI infrastructure cost: "the biggest lever is utilization, not the hourly rate."

## Why this is different from cloud cost for web apps

If you've done FinOps for services, you know rightsizing, reserved instances and tagging. GPUs change the weights:

- **One unit is very expensive.** An 8× H100 machine on AWS on demand costs around $55 an hour, about $6.88 per GPU-hour (aggregator figure; check the EC2 pricing page).
- **Prices went up in 2026.** The SemiAnalysis H100 one-year contract index rose from $1.70 to $2.35 per GPU-hour between October 2025 and March 2026. A neocloud rental index rose from $2.00 to $2.88 by October 2026. Own-versus-rent maths done in 2025 is out of date.
- **Interruptions cost more.** Losing one spot instance in a 64-GPU synchronous job stops all 64.
- **Data has gravity.** Moving a petabyte out of AWS costs about $20k over Direct Connect and $50–60k over the internet. Fine once; ruinous every epoch.

## The levers

| Lever | Options | What the evidence says |
|---|---|---|
| How you buy | On-demand; spot; savings plans and reservations; AWS Capacity Blocks; neocloud contracts; own or colo hardware | Commit to what's always busy; use spot for overflow that can restart; on-demand only for bursts |
| Which GPU | H100/H200 for training; L4/L40S for evaluation, curation and small inference | Many jobs don't need an H100. Sensor simulation needs ray-tracing cores, which the L40S has and the H100 doesn't. |
| How busy the GPUs are | Queues and quotas (Kueue), MIG, low-priority backfill, idle reaping for interactive work | The biggest lever. One tool vendor estimates fragmentation and oversized requests waste 15–25% of GPUs; AI21 measured fragmentation falling from 15% to 8% after Kueue. |
| How efficient each job is | BF16/FP8 precision, data-loader stalls, scaling efficiency | A GPU waiting on data is paid idle time (Part 5) |
| Who sees the bill | OpenCost (CNCF), Kubecost (IBM since 2024), cloud billing exports; showback vs chargeback | Visibility changes behaviour; how much depends on the incentives |
| Where the data sits | Compute next to data, storage tiers | Storage for a large fleet is a GPU-sized bill (Part 3) |

### What practitioners actually say

- **Process beats tooling.** "'Researchers holding GPUs just in case' isn't solved by a scheduler; it's solved by implementing chargeback/showback... The tool is 20% of the solution; the other 80% is process."
- **The real loss isn't electricity.** A viral r/mlops post claimed 16 idle H100s wasted $28k a month on power. Commenters showed the power maths was about 20 times too high and that the post was an ad. The point that survived: "the real loss isn't the idle kilowatts; it's the depreciation on a $30k piece of hardware." Treat circulating cost claims with suspicion.
- **Small fleets can skip the tooling.** "We're small and only run ~128 GPUs so the engineering time to improve utilization is often a wash."

### Own, rent from a neocloud, or use a hyperscaler?

- **Against hyperscaler prices, owning breaks even at roughly 50–80% sustained utilisation over three years** in published models. Compare against one-year reserved prices, not on-demand, or owning looks better than it is.
- **Against neocloud prices, several analyses find owning rarely wins** once staff, power and depreciation are counted. Most of these models come from companies selling hardware or rental, so treat them as biased in both directions.
- **For hardware you already own, the test is marginal running cost** (power, space, support) against renting. What you paid is gone either way.
- **Practitioners who've run owned clusters say the operations burden is overstated.** "In my three years... I had to go to the datacenter as an emergency just once."

## My design for the example company

Recap: 128 H100s in the colo (owned), 256 H100s on a one-year AWS reservation, 128 L40S in AWS for evaluation and curation, five teams, the Kueue setup from Part 2.

```diagram
gpu-cost-design
A capacity stack over one week, bottom to top. Base layer: prepaid capacity, the owned colo H100s and the reserved AWS H100s and L40S, running team quota work placed by data location. Second layer: low-priority backfill of the same prepaid GPUs with nightly evaluation, curation and research jobs, preempted whenever quota work arrives. Third layer: spot instances only for restartable overflow when prepaid capacity is full. Top layer: Capacity Blocks booked for a specific large run with a firm start date. Alongside: notebooks on MIG slices that are suspended after inactivity, an idle rule for notebooks and dev inference only, and a showback report per team from Kueue admission metrics, DCGM utilisation and OpenCost with a custom colo price.
```

1. **Prepaid capacity is the base.** The colo and the AWS reservation are both paid whether used or not. Which one a job runs on is decided by data location (Part 2), not cost.
2. **Idle prepaid GPUs are backfilled, not left empty.** Nightly evaluation, curation and research jobs run at a low priority and are preempted the moment quota work arrives. That's Photoroom's pattern: research jobs on idle inference GPUs at a very low priority, about 1,000 otherwise-idle GPU-hours a week.
3. **Spot only for overflow.** It's for restartable work when prepaid capacity is full, never the default for paid-for GPUs. Big synchronous runs never go on spot.
4. **Capacity Blocks only for a run with a firm date.** They're paid upfront, can't be cancelled, can be booked at most 8 weeks ahead, and savings plans don't apply. A run that slips burns the block.
5. **The right GPU for each job.** Evaluation, curation and simulation run on L40S. H100s are for training.
6. **Notebooks share MIG slices**, are suspended after inactivity rather than killed, and each person has a cap on interactive GPUs.
7. **The idle rule covers only notebooks and development inference:** no kernel activity or no requests for an hour. Training jobs are judged by step progress (Part 5), and low utilisation on a running job raises an alert to its owner, never a kill. A training job legitimately idles while restoring a checkpoint or evaluating, and a hung job shows high utilisation anyway. If utilisation is used, name the metric. In current DCGM exporters, SM activity is `DCGM_FI_PROF_SM_UTIL_RATIO`, off by default, and it's a better signal than plain "GPU utilisation", which is easy to game.
8. **Showback per team, and a quarterly quota review.** The report covers:
   - **allocated vs used GPU-hours**, from Kueue's admission metrics and DCGM;
   - **cost per training run**, priced by OpenCost with a custom colo price per GPU-hour, built from amortised hardware, power, space and support (OpenCost's on-prem default is a placeholder);
   - **guaranteed quota shown whether used or not**, which is what makes teams give quota back;
   - **GPU-hours lost to platform failures, credited back to the team** (Part 5), so bad nodes aren't billed to the people who suffered them.

**Why showback and not chargeback?** Five internal teams with fixed quotas are already rationed by the quota. Charging money between them adds accounting without changing who gets GPUs. Chargeback earns its place when teams buy capacity from their own budgets, or when the GPUs are shared with other business units.

**How I'd size commitments.** Commit to the base load you've *measured*, such as the 20th percentile of the last 90 days' usage, not to a price forecast. Ladder the terms so they don't all renew at once. And price the risk of locking in a hardware generation: committing to H100s for a year while B200 and B300 instances are on offer may age badly. "Prices are rising, so lock in now" is market timing.

**What utilisation is worth.** Going from 50% to 70% cuts the cost of each *useful* GPU-hour by about 30%. That's as much as a good commitment discount, but it isn't cash on its own: the GPUs are prepaid. It becomes money when the next reservation or hardware purchase can be smaller, or when overflow spend on spot and Capacity Blocks drops. That's how I'd present it to finance.

**The colo's full cost.** About 10 kW per 8-GPU server for power and cooling, space per kW-month, remote hands, spare parts and the Direct Connect ports. The decision to revisit is the *next* hardware purchase, against neocloud and reserved prices at that time.

### What my own project showed

My Model Hosting lab added an idle rule and an OpenCost view to a small model-serving cluster on kind. It flags deployments that hold resources with no traffic. That shows the mechanism, not GPU savings: there were no GPUs, and OpenCost used default prices.

## The answer changes when...

| Condition | I'd choose |
|---|---|
| Utilisation stays above ~60–70% for years, and there are facilities staff | Buy or colo more |
| Bursty research or spiky demand | Cloud or neocloud on-demand plus spot |
| Teams fund their own GPUs, or GPUs are shared across business units | Chargeback, not just showback |
| Petabytes in one cloud | Train in that cloud; price data movement into every alternative |
| Around 100 GPUs, small team | Simple quotas, idle rules for notebooks and showback. No cost platform. |

## What I'd measure

- Allocated vs used GPU-hours, per team, per month.
- Cost per training run and per 1,000 evaluation scenarios.
- Share of GPU-hours that are quota work, backfill, spot and Capacity Blocks.
- Data-loader wait as a share of GPU time.
- Storage cost per vehicle-day (Part 3).

## FAQ

**Is Kubecost still safe to use after IBM bought it?** IBM says it will keep investing, and OpenCost, the open-source core, is a CNCF project. I'd build on OpenCost's data either way.

**Why not move everything to the cheapest neocloud?** The data lives in AWS (Part 3). Every alternative has to include the cost of copying datasets there, and that cost repeats for every new dataset version.

**Are spot GPUs actually available?** For mid-range GPUs, mostly. For H100s during a shortage, often not, which is why the design never depends on spot for anything urgent.

## Why this matters

A 500-GPU fleet at 50% real utilisation wastes the price of 250 GPUs. Raising that, putting each job on the right GPU, and committing only to measured demand is worth as much as any discount you'll negotiate. It comes mostly from rules and visibility, not new tools.

## Links

- r/FinOps, costs of AI infrastructure: https://www.reddit.com/r/FinOps/comments/1yczwmr/costs_of_ai_infrastructure/
- r/mlops, "Idle GPUs are bleeding money" (and the replies): https://www.reddit.com/r/mlops/comments/1op6p00/idle_gpus_are_bleeding_money_did_the_math_on_our/
- Photoroom, using idle GPUs: https://www.photoroom.com/inside-photoroom/using-idle-gpus-with-skypilot
- SemiAnalysis on rising GPU rental prices: https://newsletter.semianalysis.com/p/the-great-gpu-shortage-rental-capacity
- AWS GPU price cut (June 2025): https://aws.amazon.com/blogs/aws/announcing-up-to-45-price-reduction-for-amazon-ec2-nvidia-gpu-accelerated-instances
- EC2 Capacity Blocks: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-blocks.html
- AWS Direct Connect pricing: https://aws.amazon.com/directconnect/pricing/
- OpenCost on-prem pricing configuration: https://opencost.io/docs/configuration/on-prem
- DCGM exporter default counters: https://github.com/NVIDIA/dcgm-exporter/blob/main/etc/default-counters.csv
- Red Hat on Kueue with Dynamic Resource Allocation for GPU quotas: https://developers.redhat.com/articles/2026/10/02/smarter-gpu-sharing-how-red-hat-build-of-kueue-works-with-dynamic-resource-allocation
- My Model Hosting write-up: /blog/model-hosting-design
- Back to the start: [Part 0 — There is no one MLOps architecture](/blog/mlops-architecture-styles)
