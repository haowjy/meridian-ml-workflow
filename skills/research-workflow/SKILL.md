---
name: research-workflow
description: "Load for the lifecycle of an AI/ML research track: framing and skepticism rules, unfiltered independent audit gates, spend and proxy discipline, three-layer research memory, and shipping verified code and findings."
model-invocable: false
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
  and scout external baselines, papers, repos, and frontier signals
  (`resources/frontier-scouting.md`) when an approach choice or direction is
  open. Cite a saved file, run output, or read paper/URL for every claim; mark
  memory or unopened links unchecked, treat social posts as leads, and check
  papers for evals and transfer.
- **Label every run's split status:** `EXPLORATORY` (tuning, probing, adaptive
  search) or `CONFIRMATORY` (locked protocol evaluated once on a reserved
  confirmation split with zero adaptive retries or selection on its outputs).
- **Proxy scope:** When a run uses a smaller, quantized, or reduced proxy that
  differs from the declared deployment or study target, treat it as a plumbing
  check—never as target calibration—and state explicitly what transfers.
- **Spend and compute discipline:** Prefer local and `$0` compute first. Before
  any paid cloud or API run (including paid preflight), write the plan (what
  runs, expected cost/tokens or GPU-hours, hard stop) in the work directory and
  get human approval. When an instruction touches GPU time, money, or what
  counts as a result, state in one line which reading you are taking before
  starting.

## Plan Code, Build, and Freeze Before Measuring

When repository code (harnesses, dataset builders, trainers, evaluators) must
be built or changed, load `/dev-workflow` **before the first source edit** so
structural planning, `/pre-dev`, and engineering fixes finish *before* freezing
the measured revision.

Load `/experiment-design` to settle the hypothesis, matched controls, per-outcome
claim ceilings, win/kill criteria, frozen content-hash manifest, fail-closed
input provenance, and Experiment Receipt contract. Separate **build** from
**execution**: finish engineering fixes and pass the pre-run gate before
releasing significant or paid runs. Any edit to the frozen comparison contract
or to an executing run's measured revision invalidates the affected evidence
until re-verified.

## Audit Gates (Unfiltered 2nd Opinion + Passing Verdict)

Get an independent 2nd opinion from `research-reviewer` (a fresh session, and a
different model family when available) by passing **unfiltered file paths, the
pre-registered protocol/claim, and the audit question only**—never your summary,
interpretation, or defense of the result.

1. **Pre-run gate** (before significant or paid compute spend, or before
   trusting a new dataset or evaluator): requires a `valid` or `valid with
   caveats` pre-run verdict.
2. **Post-run gate** (before promoting a win, reporting headline numbers,
   adopting a revised comparison, or **ruling out a variant or changing
   research direction on the strength of a result**): inspect the receipt, raw
   post-preprocessing inputs, and verbatim or visual outputs yourself, then
   require a `valid` or `valid with caveats` post-run verdict. *(Routine
   exploratory attempts discarded under an adaptive loop's pre-agreed selection
   rule do not require a fresh reviewer on every iteration.)*
3. **High-stakes kill-argument check (optional):** before a major promotion,
   paper submission, or large compute commitment, ask a fresh
   `research-reviewer` to test the strongest plausible rejection argument
   against the raw artifacts (supplementary to the stage verdict).

Handle non-passing verdicts strictly:
- **`needs evidence`** → collect the missing receipts, raw artifacts, or
  controls and re-audit.
- **`confounded`** → return to design or fix the defect and re-run. A failed
  audit can trigger metric or baseline repair: freeze and independently review
  the replacement protocol, then re-score or rerun all comparable arms and
  audit the revised comparison before relying on it. **If confirmation results
  informed the revision, label the revised comparison `EXPLORATORY`; confirm
  it only on untouched reserved data under the newly frozen protocol.**
- **No laundering loops:** never iterate `edit → re-audit → repeat until clean`
  by rewording or dropping flagged spans. Re-audits confirm the underlying
  defect is fixed or the unsupported claim is honestly withdrawn.

A human decision to proceed or spend under uncertainty is allowed, but that
run stays labeled unverified—never report or promote it as verified evidence.

## Execute, Classify, and Supervise

- **One preflight owner:** Run one short (<5 min) non-confirmation preflight
  per `/experiment-design` before any long job, and reuse its matching receipt
  across follow-up steps.
- **Keep runs recoverable and clean:** Resume from saved checkpoints rather
  than adding fragile edge-case code; prune failed multi-GB checkpoints and
  optimizer states once audited per project storage rules.
- **Classify every run before interpreting it:**
  - `calibration-only` — sizing, smoke test, threshold check; never promoted
  - `infra-failure` — crash, OOM, misconfiguration; fix and log without scientific claims
  - `official-candidate` — matches frozen manifest and receipt checks; eligible for audit
  - `surprising` — unexpected jump, collapse, or contradiction; verify raw artifacts first
  - `design-failure` — setup cannot answer the hypothesis; return to design

## Verify Surprises Outside

When a result surprises you or contradicts priors, verify it exhaustively on
the raw artifacts first. Once verified (not an infra or loader bug), compare
against external papers, repos, issue trackers, and practitioner reports
(`resources/frontier-scouting.md`), and report whether and why your result
agrees or differs.

## Research Memory and Context Hygiene

Keep three distinct layers using the paths declared in the consuming project's
`AGENTS.md` or KB (ask if none are configured):

| Layer | Purpose | Hygiene rule |
|---|---|---|
| Program index | Cross-track state: best audited `CONFIRMATORY` results, active tracks, pointers | Update only for independently audited results or settled direction changes |
| Rolling findings ledger | Distilled hypotheses, `CONFIRMATORY` vs `EXPLORATORY` outcomes, failure causes, ruled-out confounds | Cap around ~250 lines; prune superseded detail instead of appending raw logs |
| Machine run ledger | Exhaustive record: run IDs, receipts, configs, raw output/log paths | Append every run including discards, crashes, and calibration runs |

When an exploratory track plateaus, **fork and flush**: distill what was
learned (including why prior attempts failed) into the findings ledger, invert
a core assumption, and start a fresh context instead of grinding in one long
transcript.

## Report, Ship, and Publish

- **No bare tables or hidden dips:** Report every capability and slice
  separately (including regressions, dips, and before/after general-capability
  deltas against base). Trace every reported number to a saved receipt or log,
  and explain what it measures, on what data, compared against what, what the
  difference means, and concrete raw examples.
- **Ship code and KB:** Complete `/dev-workflow` through verification,
  `/rethink-structure` (on sprawling experiment branches), `/post-dev`, and
  `kb-lead` KB synthesis. `/dev-workflow`'s automatic push and PR instructions
  apply **only to private destinations**; obtain explicit human approval before
  any public push, public PR, attachment upload, or model, dataset, space, or
  writeup publication.
