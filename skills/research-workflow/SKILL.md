---
name: research-workflow
description: "Load for the lifecycle of an AI/ML research track: framing and skepticism rules, canary-before-scale discipline, stage-matched independent audit gates with a 2-round pre-run cap, exploratory iteration, milestone KB capture, and shipping verified code and findings."
model-invocable: false
skills:
  load: [work-artifacts, explore-and-engage, intent-modeling]
  available: [experiment-design, experiment-audit, dev-workflow, pre-dev, post-dev, structure-rethink, kb-capture, knowledge-layers, qi-maintenance, llm-writing, first-principles, prior-art, atlas, research-web, diagnose, shared-workspace]
metadata:
  type: reference
---

# Research Workflow

Doubt every source and every result—especially your own, and most when a win
looks unusually clean or large. Treat an unexpected jump as suspected leakage,
silent fallback, weak control, or metric inversion until raw inputs and outputs
prove otherwise.

Research is not a linear pipeline: a surprise, failed preflight, literature
finding, or confound audit reopens design at any point. Where a named agent is
unavailable, run its pass yourself in a clean frame—**except** for independent
review (`research-reviewer`): self-checking is useful evidence, never
independent certification. If no fresh independent reviewer can run, report the
evidence as unverified and hold the gated decision.

## Frame, Sources, and Spend

- **Ground before building:** Check prior project work (`/explore-and-engage`)
  and scout external baselines, papers, repos, and issue trackers
  (`/research-web`, `/prior-art`) when an approach choice or direction is open;
  separate transferable mechanisms from scale. Cite a saved file, run output, or
  read paper/URL for every claim; mark memory or unopened links unchecked, treat
  social posts as leads, and check papers for evals and transfer.
- **Label every run's split status:** `EXPLORATORY` (tuning, probing, adaptive
  search) or `CONFIRMATORY` (locked protocol evaluated once on a reserved
  confirmation split with zero adaptive retries or selection on its outputs).
- **Proxy scope:** When a run uses a smaller, quantized, or reduced proxy that
  differs from the declared deployment or study target, treat it as a plumbing
  check—never as target calibration—and state explicitly what transfers.
- **Spend discipline:** Prefer local and `$0` compute first, while counting
  agent orchestration, audits, and sweeps as real quota spend. Before any paid
  cloud or API run (including paid preflight), write the plan (what runs,
  expected cost or GPU-hours, hard stop) in the work directory and get human
  approval. When an instruction touches GPU time, money, or what counts as a
  result, state in one line which reading you are taking before starting.
- **Canary before scale or hardening:** Before bulk generation/labeling spend or
  heavy harness hardening, run a small real-data canary (e.g., 20–50 items or a
  few blind human-readable samples) and inspect raw outputs for shortcuts,
  prompt-induced hallucinations, and whether the premise holds up.

## Build and Audit Gates

When repository code (harnesses, dataset builders, trainers, evaluators) must be
built or changed, load `/dev-workflow` **before the first source edit** and
`/experiment-design` to settle controls, split hygiene, and receipts. Separate
**build** from **execution**: finish engineering fixes before freezing the
measured commit.

Keep code review and scientific auditing separate: `reviewer` reviews repository
code once when the branch is ready to merge (never in parallel with
`research-reviewer` on every experiment tweak).

Get an independent 2nd opinion from a single `research-reviewer` (a fresh
session, and a different model family when available within project/user model
policy; add a second reviewer only for a specific risk a single pass would miss)
by passing **unfiltered file paths, the pre-registered protocol/claim, and the
audit question only**—never your summary, interpretation, or defense:

1. **Pre-run gate (scoped strictly to the stage being released):** Required
   **only** before paid spend, bulk generation (on the canary first), or locked
   `CONFIRMATORY` runs. Requires `ready`. When the stage relies on a scorer or
   verifier, include real pilot outputs for the auditor to replay. For `$0`
   exploratory probes and draft design docs, run a tiny pilot and inspect raw
   outputs instead of pre-run auditing.
2. **Post-run gate:** Required before promoting a win, reporting headline
   numbers, adopting a revised comparison, or **ruling out a variant or changing
   direction on a result**. Inspect the receipt, raw post-preprocessing inputs,
   and verbatim or visual outputs yourself, then require `valid` or `valid with
   caveats`. *(Routine exploratory attempts discarded under an adaptive
   search's pre-agreed rule do not need a fresh audit on every iteration.)*

Handle non-passing verdicts strictly—and cap pre-run loops:

- **`fix first`** (pre-run) → make the named fixes and re-check, within the
  two-round cap below.
- **`needs evidence`** (post-run) → supply the missing receipts, raw artifacts, or controls
  and re-audit.
- **`confounded`** (post-run) → fix the defect and re-run. If confirmation outputs informed
  a metric or protocol revision, label the revised comparison `EXPLORATORY` and
  confirm it only on untouched reserved data under the newly frozen protocol.
- **Two-round pre-run cap:** One pre-run audit, its fixes, and one re-check. If
  Round 2 still returns blocking findings—especially repeating in the same
  defect class (such as heuristic regexes or spend-guard edge cases)—**stop
  patching**: run `/structure-rethink` or escalate the open tradeoff to your
  caller or the human. Never silently bypass a `fix first` or `confounded`
  verdict to run or merge unverified.
- **No laundering loops:** Never reword claims or drop flagged spans just to
  clear an audit; fix the underlying defect or withdraw the unsupported claim.

A human decision to proceed or spend under uncertainty is allowed, but that run
stays labeled unverified—never report or promote it as verified evidence.

## Execute, Iterate, and Verify Surprises

- **One realistic preflight:** Run one short (<5 min) non-confirmation preflight
  per `/experiment-design` that exercises real sequence length/memory, serving
  settings, and remote auth/resume before any long or paid job, and reuse its
  matching receipt.
- **Recoverable runs:** Resume long jobs from saved checkpoints rather than
  adding fragile edge-case code; prune failed multi-GB checkpoints after
  auditing.
- **Bounded exploratory iteration (`EXPLORATORY` splits only):** When running an
  adaptive search over a mutable recipe while keeping evaluation code, splits,
  and rubrics fixed:
  - Change one meaningful variable per attempt, make a clean git commit before
    measuring, and record the attempt's receipt, metrics, and **causal
    diagnosis of why** it moved *before* reverting a discard.
  - On a plateau (consecutive discards or flat best), inspect raw failure
    outputs and distill what was learned; the lead decides when to invert a
    core assumption and start a fresh context instead of grinding in one long
    transcript.
  - If raw outputs expose a flawed or inverted metric, stop optimizing it; when
    resuming under a revised metric, re-score the baseline and every comparable
    retained attempt (including prior discards) from preserved outputs.
- **Inspect trajectories and shared causes before changing the recipe:** When a
  reward moves, a result surprises you, or several failures cluster in one area,
  inspect flagged raw trajectories (errors, truncations, unclosed `<think>`,
  same-task flips, zero-variance prompt groups) to find the shared underlying
  cause before tweaking hyperparameters or patching symptoms one by one.
- **Verify surprises outside:** After confirming a surprise on raw artifacts
  (not a loader or infra bug), compare against primary papers, repos, issue
  trackers, and practitioner reports (`/research-web`), and report whether and
  why your result agrees or differs.

## Knowledge, Reporting, and Shipping

- **Knowledge capture (`/knowledge-layers`):** Keep raw receipts and run logs in
  the run output directory, active track state in the work directory, and
  throwaway scripts, raw dumps, or temp artifacts in the runtime's scratch
  folder (not `work/`). **Spawn `sweeper` at research milestones with durable
  findings**—whenever an independently audited result settles, direction
  changes, a literature/scouting batch lands, or before closing, archiving, or
  handing off a work item worth preserving—passing any scratch folders used,
  and remove scratch only after `sweeper` reports. Skip `sweeper` on trivial or
  abandoned probes with nothing durable to keep.
- **Honest claims and full slices:** State each metric's claim ceiling directly
  in headings and tables (never label unreviewed judge- or proxy-scored results
  "Proven Successes"). Report every slice separately—including regressions,
  dips, and before/after general-capability deltas against base—tracing every
  number to a saved receipt or log with concrete raw examples.
- **Plain-English readouts and human spot checks:** When the user asks to spot
  check results—or before promoting a result that rests on taste or an automated
  score—offer a short blind read (`/experiment-design`
  `resources/llm-and-rl.md` § Human Blind Checks) **first** whenever arm labels
  would bias judgment (holding arm names and scores until the read ends; if
  they skip it, say the result has had no human read). For unblinded
  walkthroughs or after the blind read, lead with what changed and what needs
  attention in plain words (no raw trainer field names or rubric jargon), paired
  with real examples in `/atlas` or the project's viewer.
- **Ship code and KB:** Complete `/dev-workflow` through verification,
  `/structure-rethink` (on sprawling experiment branches), `/post-dev`, and
  `sweeper` synthesis. `/dev-workflow`'s automatic push and PR instructions
  apply **only to private destinations**; obtain explicit human approval before
  any public push, public PR, attachment upload, or model, dataset, space, or
  writeup publication.
