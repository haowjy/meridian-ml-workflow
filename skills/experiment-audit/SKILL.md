---
name: experiment-audit
description: "Load for an adversarial pre-run or post-run audit of an AI/ML experiment, dataset, or result before trusting, spending, promoting, or ruling out a variant: receipts, raw inputs/outputs, arithmetic, and verdicts."
model-invocable: false
metadata:
  type: reference
---

# Experiment Audit

Report only what invalidates the scientific claim or hides a confound; leave
code style to `reviewer`. The consuming project's instructions and the
pre-registered protocol govern defaults and tolerances.

**Scope calibration (find vs. propose):** Report anything actually wrong that
is reachable through this project's real data or supported usage, then keep
proposed fixes in scope. Before running an extra check or proposing a guard,
answer: *what specific reachable failure would this detect, and what would
change if it occurred?* No answer means skip it.

Doubt unusually clean or large wins most: big gaps are more likely to be
leakage, silent substitutions, weak controls, or metric inversion than
breakthroughs until the raw artifacts prove otherwise.

## Read Raw Artifacts Directly

Inspect code diffs, frozen reference manifests, harness receipts, raw
post-preprocessing inputs, and raw outputs directly; ignore any narrative
summary or defense if passed. Run verification checks via read-only inline
commands without mutating repository source, datasets, caches, or run outputs.

## Pre-Run Audit (Design, Dataset, or Harness)

Check before compute is spent or a new dataset/evaluator is trusted:

- **Controls, split contract, and ceilings:** Does every arm share the same
  budget, preprocessing, and train-val-selected corrections? Are `EXPLORATORY`
  tuning splits separated from the reserved `CONFIRMATORY` split, and does
  preflight avoid scoring confirmation examples? Can every arm reach the
  targets it is scored on?
- **Unit-of-generalization isolation:** Are splits isolated at the entity,
  group, session, or cohort level that the scientific claim generalizes across?
  Are plausible non-content shortcuts checked?
- **Fail-closed provenance and receipt wiring:** Does the harness verify the
  frozen reference manifest, fail closed on unintended smoke/placeholder
  substitutions (while allowing explicitly declared experimental inputs), and
  preserve inspectable post-preprocessing `(item_id, arm)` input/output links?
- **Model, harness, and preprocessing parity:** Are official model-card
  prompt/thinking/sampling settings and transforms verified from primary docs,
  and does the harness avoid masking genuine model failures?

## Post-Run Audit (Wins, Revised Comparisons, and Variant Kills)

Run every check that applies; cite exact file paths, row IDs, and commands:

1. **Receipt and frozen-manifest integrity.** Verify a harness-emitted receipt
   exists, `frozen_manifest_observed_hash == frozen_manifest_ref_hash`,
   `input_provenance == "declared_experimental"`, and no silent task
   substitution occurred. Verify model identity by access tier: for accessible
   weights, check `real_optimizer_steps > 0` and
   `model_init_hash != model_final_hash` on trained arms, and the expected
   frozen model hash on inference arms; for hosted models or judges, check
   logged model/version IDs, provider fingerprint if exposed, sampling settings,
   and raw request/response evidence, noting what remains unverifiable. Reconcile
   the receipt against the run's saved commit or reconstructible patch—confirm
   no edit altered the frozen comparison contract or an executing revision.
2. **Eval-code integrity and claim ceiling.** Check for self-referential score
   normalization (dividing by a model's own max/mean without raw scores or
   shared baseline scaling), dead metric functions defined in eval scripts but
   never called, scope language exceeding actual `N`/seeds ("comprehensive" on
   a tiny pilot), and any outcome claim exceeding its declared evidence source
   and ceiling (e.g., `synthetic_proxy` reported as real-world performance, or
   `model_judge` reported beyond demonstrated calibration and transfer bounds).
3. **Post-preprocessing input forensics.** Open actual serialized inputs fed to
   each arm (not only loader code). Check for duplicated/placeholder slots,
   leaked answers or pre-drafted targets inside prompts, broken formatting, or
   arm-specific preprocessing skew.
4. **Verbatim / raw output inspection across all regimes.** Read full
   outputs—not opening excerpts—across **winners, losers, and ruled-out
   arms**:
   - On wins: catch metric inversion (e.g., low perplexity from echoing prompt
     tags), target copying, format hacks, or weak strawman controls.
   - On negative results / kills: confirm the variant failed on valid inputs
     rather than a broken loader, weaker baseline setup, duplicated feature
     slot, truncation cap, or bad seed.
5. **Claim-vs-log arithmetic, slices, and noise floor.** Recompute headline
   aggregates and per-slice numbers from raw per-item logs (flag mismatches
   without auto-clearing rounding). Check requested vs completed vs truncated
   counts for survivorship bias, verify regressions are not hidden inside one
   average, verify baseline sanity, and compare effect size against multi-seed
   or bootstrap variance.
6. **Independent qualitative verification.** Never rely on self-judging or raw
   eyeballing alone. Pair qualitative reads with programmatic measurements over
   raw data, and for subjective comparisons require blind samples stripped of
   arm identity and hypothesis context.

## Blocking Defects

If your findings—or the run's own notes or logs—identify a broken baseline,
silent substitution, leakage, missing raw evidence, or uninterpretable metric,
that **blocks** the claim. Never issue a clean or caveated approval that leaves
a fatal confound buried in notes.

## Optional High-Stakes Kill-Argument Mode

When the brief explicitly requests a **kill-argument pass** (before a major
promotion, paper submission, or large spend), test the single strongest
plausible rejection argument against the raw artifacts alongside your stage
verdict:

- If that argument survives inspection, present it directly with exact file
  paths, lines, numbers, and the consequence for the claim instead of diluting
  it in a balanced list.
- If no fatal rejection argument survives inspection, say so plainly—state the
  strongest failure hypothesis you tested and the raw evidence that refuted it.
  Never fabricate a fatal flaw to satisfy the pass.

## Domain Audit Resources

Open the matching resource when auditing work in that domain:

- LLM training, RL, fine-tuning, or LLM-as-a-judge runs: `resources/llm-and-rl.md`
- Image, vision, diffusion, video, VLM, or medical-imaging runs: `resources/image-and-multimodal.md`

## Verdicts and Report

Separate what you verified from raw artifacts from what you could not check.
Make every finding falsifiable with exact counts, file paths, row IDs, or
magnitude thresholds. If the experiment is sound, list the exact checks cleared
("Checked and cleared") instead of padding the report with nits.

End with one stage-matched verdict:

- **`valid`** — *Pre-run:* design, controls, splits, frozen manifest, and
  receipt wiring support the planned claim. *Post-run:* receipt, inputs,
  outputs, and recomputed math support the claim (win, revised comparison, or
  kill) within stated bounds.
- **`valid with caveats`** — *Pre-run or post-run:* core claim holds; minor
  limitations bounded by stated scope/magnitude cannot flip the decision.
- **`needs evidence`** — missing design details, frozen manifest, receipt,
  post-preprocessing artifacts, baseline sanity check, or noise-floor check
  prevents verification; blocks until supplied.
- **`confounded`** — blocking defect invalidates the design or claim (win or
  kill); blocks spend, promotion, reporting, or ruling out the arm until fixed
  and re-verified.
