---
name: experiment-audit
description: "Load for an adversarial pre-run or post-run audit of an AI/ML experiment, dataset, or result before paid/confirmatory spend, promotion, headline reporting, or ruling out a variant: receipts, raw inputs/outputs, arithmetic, and verdicts."
user-invocable: false
model-invocable: false
skills:
  load: [experiment-design]
metadata:
  type: reference
---

# Experiment Audit

Report only what invalidates the scientific claim, hides a confound, or breaches
the approved hard spend cap; leave code style to `reviewer`. The consuming
project's instructions and the pre-registered protocol govern defaults and
tolerances.

## Scope Calibration and Threat Model

Audit **reachable defects** on actual runners, real datasets, or realistic model
outputs that can flip the declared scientific conclusion or blow a real spend
cap. Before running an extra check or proposing a guard, answer: *what specific
reachable failure would this detect, and what decision would change if it
occurred?* No answer means skip it.

- **Skip adversarial-caller threat models:** mutating mock receipts in memory,
  feeding hand-crafted malformed JSON to internal helpers, or hypothetical
  off-protocol CLI overrides when the registered run config is clean.
- **Test scorers on real outputs first:** Before inventing inputs for a scorer
  or verifier, replay it on real model outputs from a pilot or earlier run
  (never reserved confirmation items), read the items, and count how many it
  scores wrong. A counterexample you invent blocks only if the same failure
  appears in those outputs, or if the scorer is a training reward and a model
  optimizing it could reach the shortcut. Otherwise list it as a known limit. If
  no real outputs exist, release only a small pilot that would produce them
  instead of probing more wordings.
- **Stage-match pre-run audits:** audit only the stage being released (never
  block Stage 1 training on downstream Stage 2/3 code). Reserve strict resume,
  billing-cap, and lock checks for paid or `CONFIRMATORY` runs.
- Doubt unusually clean or large wins most: big gaps are more likely to be
  leakage, silent substitutions, weak controls, or metric inversion than
  breakthroughs until raw artifacts prove otherwise.

## Read Raw Artifacts Directly

Inspect code diffs, split/rubric pins, `receipt.json`, raw post-preprocessing
inputs, and raw outputs directly; ignore any narrative summary or defense if
passed. Run verification checks via read-only inline commands without mutating
repository source, datasets, caches, or run outputs.

## Pre-Run Audit (Paid Spend, Bulk Canary, or `CONFIRMATORY` Gate)

Check for the stage being released:

- **Controls, splits, and ceilings:** matched budget, preprocessing, and
  train-val-selected corrections across arms; `EXPLORATORY` separated from
  reserved `CONFIRMATORY` (preflight never scores confirmation items); every arm
  can reach its scored targets.
- **Generalization isolation and shortcuts:** splits isolated on the unit the
  claim generalizes across; bulk-generation canaries checked for semantic
  grounding and non-content shortcuts, not only schema pass.
- **Provenance, spend cap, and fail-closed wiring:** clean git commit with
  audited scripts in version control, startup hash verification of pinned
  splits/rubrics/fixed config, fail-closed loading (no silent smoke fixtures),
  immutable model/adapter/embedder identities, `receipt.json` + input/output
  links, and enforced hard spend cap across retries/resume on paid runs.
- **Model, truncation, and harness parity:** primary-doc chat template, thinking
  switch, and sampling defaults; consistent end-to-end truncation layers;
  harness does not mask model failures with unapproved retries or nudges.

## Post-Run Audit (Wins, Revised Comparisons, and Variant Kills)

For runs without a passing pre-run audit, or changed after one, also verify the
applicable Pre-Run checks above against what actually ran. Cite exact file
paths, row IDs, and commands:

1. **Receipt and provenance integrity.** Verify every applicable field of
   `/experiment-design`'s `receipt.json` contract against actual files on disk
   (clean `git_sha`, split/rubric/config pins, `declared_experimental`
   provenance, immutable model/adapter identities, `real_optimizer_steps > 0`
   and movement past serving precision on trained arms; logged model/version IDs
   and raw request/response logs on hosted APIs, noting what remains
   unverifiable).
2. **Eval-code integrity and claim ceiling.** Catch self-referential score
   normalization without raw baselines, dead metric functions, and scope
   language exceeding actual `N`/seeds or evidence tier.
3. **Post-preprocessing input forensics.** Open actual serialized inputs fed to
   each arm for duplicated/placeholder slots, leaked answers or pre-drafted
   targets, broken formatting, hidden truncation, or arm-specific preprocessing
   skew.
4. **Verbatim / raw output inspection across all regimes.** Read full
   outputs—not opening excerpts—across **winners, losers, and ruled-out arms**:
   - *Wins:* catch metric inversion, target copying, format hacks, fabricated
     compiler-passing structure, or weak strawman controls.
   - *Negative results / kills:* confirm failure on valid inputs rather than a
     broken loader, truncation cap, or bad seed; for a trained arm, verify its
     settings were researched and swept per `/experiment-design` with the same
     budget as the baseline (otherwise the claim is only "did not work at these
     settings", never that the idea fails).
5. **Claim-vs-log arithmetic, slices, and noise floor.** Recompute headline and
   per-slice numbers from raw per-item logs (flag mismatches without
   auto-clearing rounding), check requested vs completed vs truncated counts for
   survivorship bias, verify regressions are not hidden in an average, and
   compare effect size against multi-seed or bootstrap variance.
6. **Programmatic + qualitative pairing.** Never audit by eye alone: pair
   qualitative or visual inspection with programmatic measurements over raw
   data, arrays, or masks, and require blind samples stripped of arm identity
   for subjective claims.

## Blocking Defects

A broken baseline, silent substitution, leakage, missing raw evidence, or
uninterpretable metric that affects the claim **blocks** it—never bury one in
the notes of a passing verdict.

Report cost and safety problems (spend caps, billing, session cleanup) under
their own **Cost and safety** heading. Before a run, a reachable breach of the
approved hard spend cap holds the launch. After a run, it never changes the
verdict on the result.

## Domain Checks

Open the matching resource listed in `/experiment-design` § Domain Resources
(data and splits, LLM/RL/judges, or vision/diffusion/multimodal) to check
domain-specific failure modes.

## Verdicts and Report

Separate what you verified from raw artifacts from what you could not check.
Make every finding falsifiable with exact counts, file paths, row IDs, or
thresholds. If the experiment is sound, list the exact checks cleared ("Checked
and cleared") instead of padding with nits.

End with one verdict for the stage audited:

**Pre-run** (no result exists yet, so nothing can be `confounded`):

- **`ready`** — design, controls, splits, provenance, and receipt wiring support
  the planned claim, and no reachable spend-cap breach remains. List any known
  limits that cannot flip the decision.
- **`fix first`** — a blocking defect, missing evidence, or a reachable
  spend-cap breach holds the launch. Name each fix and whether it is about
  validity, evidence, or cost.

**Post-run:**

- **`valid`** — receipt, inputs, outputs, and recomputed math support the claim
  (win, revised comparison, or kill) within stated bounds.
- **`valid with caveats`** — the core claim holds; the limits you list cannot
  flip the decision.
- **`needs evidence`** — a missing receipt, artifact, baseline check, or
  noise-floor check prevents verification; blocks until supplied.
- **`confounded`** — something other than the claimed cause could explain the
  actual result, or a defect in the real data, inputs, or scoring makes it
  unusable. Name the alternative explanation or defect and the rows that show
  it. Blocks promotion, reporting, or ruling out the arm until fixed and
  re-verified.
