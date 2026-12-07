---
title: "The model evaluation pipeline: release gates you can trust"
date: 2026-12-07
excerpt: Part 4 of the MLOps architecture series. Most release gates check one number on one test set. For a model that acts in the world, that number can rank models backwards. Tiered evaluation, gates that survive noise, test sets that don't wear out, and a signed release - and what each costs.
tags: [MLOps, Evaluation, Model Release, Design]
kind: design
---

*What you'll get: why a single test score is a weak release gate, the options for what to evaluate on and how, a gate design that copes with noisy simulations, how to keep test sets honest, and what "release" means when the model ships inside a car. Design, not a build. My Model Sign-off project built a much simpler gate for a tabular model; I say below what it does and doesn't cover.*

**The series:** [Part 0 styles](/blog/mlops-architecture-styles) · [Part 1 orchestration](/blog/ml-workflow-orchestration) · [Part 2 GPU scheduling](/blog/gpu-workload-scheduling) · [Part 3 driving data](/blog/driving-data-at-scale) · **Part 4 evaluation** · [Part 5 reliability](/blog/training-reliability) · [Part 6 cost](/blog/gpu-compute-cost)

## The problem, in plain words

Before a new model replaces the old one, something has to say "this one is better, and it isn't worse anywhere that matters". That's the **evaluation pipeline**, and its verdict is the **release gate**.

The usual version is one number on one test set: accuracy went up, ship it. For a model that drives a car, that can be badly wrong.

- **Replay scores can rank models backwards.** The nuPlan study compared scores from replaying recorded drives (**open-loop**: the model predicts, but its predictions don't change what happens next) with scores from simulations where the model actually drives (**closed-loop**). They showed **little or even negative correlation**.
- **Learned planners lost to a simple rule-based one** in the closed-loop tests.
- **Waymo agrees.** In 2026 it wrote that replaying recorded data "is insufficient".

## Why this is different from CI tests

If you know CI, you know test suites and gates. ML evaluation adds:

- **Results are statistical, not pass/fail.** A model can be better on average and much worse on cyclists at night. And simulations with reactive traffic are random: run the same model twice and some scores move.
- **Test sets wear out.** Reusing the same gate set release after release makes models look better than they are.
- **The right test can be expensive.** Closed-loop simulation can cost more than training.
- **Some decisions need a person.** For safety-critical releases, the gate produces evidence for a reviewer. It doesn't replace one.

## The decisions

| Decision | Options |
|---|---|
| What to evaluate on | Random holdout; **scenario suites** per skill and situation (merges, unprotected turns, night rain); a **regression suite** of past failures |
| How (for driving) | Open-loop replay; **pseudo-closed-loop** (NAVSIM-style: cheaper and closer to closed-loop, though a 2026 study still found ranking flips); closed-loop simulation; hardware-in-the-loop; road testing |
| Where the simulator comes from | Build in-house; buy (Applied Intuition, Foretellix, NVIDIA's tools); open source (CARLA, Waymax, nuPlan) |
| Where results live | Experiment tracker (MLflow, W&B); a **metric store**: one row per model × scenario × metric × run |
| How results gate | Absolute thresholds; beat the current model by a margin; **no meaningful regression on critical scenarios**; human sign-off; shadow mode |

**Not every team needs closed-loop.** Perception and prediction models are fairly gated on per-slice open-loop metrics, such as detection accuracy or trajectory error on held-out drives. Closed-loop matters when something that changes *driving behaviour* changes: the planner, or the full stack.

## Three kinds of test set, kept apart

Test sets go stale and leak. Three separate sets handle that:

1. **The regression suite never shrinks.** Every past failure becomes a scenario that must pass, forever. It answers "did we break anything we fixed before?", not "how much better are we?"
2. **The measurement set rotates.** Each release adds fresh scenarios mined from recent weeks and retires the oldest.
   - **Why:** reusing the same set inflates results. One practitioner on r/mlops, working with a tabular model, reported a gain of +0.013 AUC on the reused set but only +0.006 on unseen cases.
   - **The theory:** Dwork and colleagues' work on reusable holdouts explains why a reused test set overfits.
3. **The sealed set is for release decisions only.** Model teams can't browse it, so nobody tunes to it.

**Leakage control.** Part 3's similarity search would happily pull the very drives evaluation scenarios were cut from, and then the gate measures memory, not skill. So evaluation drives are held out by log, time window and, where possible, route. The curation search excludes them by construction (a join against a hold-out table).

## A gate that survives noise

"No critical scenario may regress" sounds strict and simple. With hundreds of scenarios and random simulations, some regress by chance on every run. The gate then blocks every release, and people learn to override it. So:

- **Each scenario runs with several random seeds.** Challenger and champion are compared **paired**: same scenarios, same seeds.
- **Critical scenarios use a non-inferiority test.** They fail only if the regression is confidently bigger than an agreed tolerance.
- **The other scenarios get false-discovery-rate control** (Benjamini–Hochberg). Flagged scenarios go to the reviewer, not straight to "fail".
- **The gate tests itself.** Run the current model against itself (an A/A test). If the gate flags anything, it's flaky, and that's the cheapest calibration you can do.

## My design for the example company

Recap: five model teams plus a three-person safety and evaluation group that owns the scenario library, 128 L40S GPUs in AWS for evaluation, and a safety reviewer who signs releases.

```diagram
model-evaluation-pipeline
A swimlane across model team, safety and evaluation group, safety reviewer and fleet operations. Tier 1 on every change: unit scenarios and per-slice open-loop metrics in CI, minutes. Tier 2 nightly on L40S GPUs at low priority: hundreds of scenarios with several seeds, scored pseudo-closed-loop on the model compiled for the car's computer, results written to a metric store table. Tier 3 for release candidates: closed-loop simulation across the full library, the regression suite and the sealed set, then hardware-in-the-loop on the vehicle computer. The gate compares challenger and champion paired by scenario and seed: non-inferiority on critical scenarios, false-discovery control on the rest, flagged items to review. Output: an evidence bundle whose hashes cover the model, the compiled engine, code and the dataset tag. The reviewer approves a Git pull request that pins them. Fleet operations releases the vehicle software build to test cars in shadow mode, then with control; rollback is releasing the previous build.
```

1. **Tier 1, every change (minutes):** unit scenarios and per-slice open-loop metrics in CI. Cheap, catches obvious breakage, never ships anything on its own.
2. **Tier 2, nightly (hours):** hundreds of scenarios with several seeds, scored pseudo-closed-loop. It runs on the evaluation GPUs at a low priority, filling idle reserved capacity rather than buying spot (Part 6). It evaluates **the model compiled for the car's computer**, not the training checkpoint, because quantisation and compilation change behaviour.
3. **Every result is a row in the metric store.** That's an Iceberg table queried with Trino or Athena, not a new system. The key includes everything that makes a comparison valid: model version, scenario and scenario version, simulator version, metric and metric-code version, seed, and the evaluation dataset tag. Without the simulator and metric versions, "compare the last 30 releases" compares apples with oranges.
4. **Tier 3, release candidates only (a day):** closed-loop simulation across the full library, the regression suite and the sealed set, then **hardware-in-the-loop** on the actual vehicle computer.
5. **The gate applies the noise rules above** and produces an **evidence bundle**. The bundle records hashes of the model, the compiled engine, the code and the dataset tag, so a reviewer can trace a car's behaviour back to its data in a few hops.
6. **The safety reviewer approves a Git pull request** that pins those hashes. That's the GitOps pattern from my Model Sign-off project. The MLflow alias (`@champion`) is set by automation after the merge, as a convenience pointer. It isn't the record of truth: MLflow's docs call an alias "a mutable, named reference" and keep no history of changes.
7. **A release is a vehicle software build**, shipped over the air to test cars. It runs in **shadow mode** first: the model drives virtually alongside the current one without control. Rollback means releasing the previous build, not flipping a pointer.
8. **Shadow-mode disagreements feed Part 3, with limits.** On 200 cars two models disagree constantly in small ways. So only disagreements above a threshold, such as diverging trajectories or a different decision, are kept. They're scored, deduplicated against the existing library and capped per vehicle-day. The best are uploaded first; the evaluation group reviews them and promotes some to scenarios.

**Where the simulator comes from.** For a company this size I'd **buy** a commercial simulation platform and build scenarios in-house. Building a reactive closed-loop simulator is a multi-year team effort, and the scenarios are the part that's specific to your cars and cities. The answer changes when simulation *is* the product advantage (the frontier labs' neural simulators) or when budget forces open source (CARLA, Waymax).

**What it costs.** Rough sizing: 2,000 scenarios × 5 seeds × 30 simulated seconds is 300,000 simulated seconds. A simulator running at real time on one L40S per run needs about 83 GPU-hours, under an hour across the 128 evaluation GPUs. Sensor-rich simulation runs slower than real time, so budget several times that. Tier 3 is where the cost sits; that's why it runs only for candidates.

**The frameworks the evidence feeds.** A safety case for automated driving typically draws on ISO 26262 (functional safety), ISO 21448 / SOTIF (safety of the intended function) and UL 4600 (autonomous products). This design produces evidence those processes use. It doesn't claim compliance with any of them.

### What my own project tested

My Model Sign-off project built a small version of steps 5 and 6 for a credit-risk model:
- **What it has:** per-slice checks against the current model; a pass / needs-review / fail verdict; promotion through a Git pull request and an MLflow alias, on Argo Workflows and Argo CD in a kind cluster.
- **What it doesn't have:** simulation, seeds and statistical tests, rotating test sets, or a metric store.

## The answer changes when...

| Condition | I'd choose |
|---|---|
| A tabular model with a cheap, fresh holdout | Registry alias + "beat the champion by a margin" CI job. No metric store, no seeds. |
| Labels are slow or expensive (fraud, medical) | Rotate test sets; gate the decision threshold separately from the ranking score |
| Many downstream sites or customers | Per-site gates and the option to pin the old version, at the cost of serving several versions |
| No simulator yet | Pseudo-closed-loop scoring plus heavy shadow mode, stating plainly that closed-loop evidence is missing |
| An LLM application | Evaluation sets with graded rubrics and LLM judges calibrated against people, same tiering |

## What I'd measure

- Evaluation GPU-hours per release, by tier.
- How often Tier 3 rejects what Tier 2 passed. If never, Tier 2 might be enough; if often, Tier 2 is too weak.
- The gate's A/A flake rate.
- Gain on the measurement set vs gain on fresh cases (the worn-out test set check).
- Time from "candidate ready" to "signed".

## FAQ

**Isn't shadow mode enough?** It shows where the new model disagrees, not who's right. It finds questions; simulation and review answer them.

**Who owns the scenario library?** The safety and evaluation group. Model teams add scenarios from every failure, and those never leave the regression suite.

**Can an LLM judge replace the human sign-off?** Not for safety-critical releases. It can sort and summarise the evidence.

## Why this matters

A weak gate fails silently: models look better on paper and worse on the road. A gate that compares per scenario, survives noise, refreshes its test data, tests what actually ships and ends with a signature turns "we think it's better" into evidence.

## Links

- "Parting with Misconceptions about Learning-based Vehicle Motion Planning" (nuPlan): https://arxiv.org/html/2306.07962v1
- NAVSIM: https://arxiv.org/pdf/2406.15349
- Cross-benchmark ranking study (2026): https://arxiv.org/abs/2605.00066
- Waymo, "10 AI lessons" (2026): https://waymo.com/blog/2026/08/10ailessons/
- Aurora, virtual testing: https://aurora.tech/blog/virtual-testing-the-invisible-accelerator
- r/mlops, gating continual model updates: https://www.reddit.com/r/mlops/comments/1y6pe37/how_are_teams_gating_continual_model_updates/
- MLflow docs, model registry and aliases: https://mlflow.org/docs/latest/ml/model-registry/
- Google Cloud, MLOps continuous delivery levels: https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning
- My Model Sign-off write-up: /blog/model-signoff-design
- Next: [Part 5 — Training that survives broken GPUs](/blog/training-reliability)
