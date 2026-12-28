---
name: experiment-audit
description: "Load for an adversarial pre-run or post-run audit of an AI/ML experiment, dataset, or result before paid/confirmatory spend, promotion, headline reporting, or ruling out a variant: receipts, raw inputs/outputs, arithmetic, and verdicts."
model-invocable: false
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

- **Do not return `confounded` for adversarial-caller or toy-fuzzing threat
  models:** mutating mock receipts in memory, feeding hand-crafted malformed
  JSON to internal helpers, hypothetical off-protocol CLI overrides when the
  registered run config is clean, or contrived natural-language edge cases
  against a heuristic verifier that real model outputs do not trigger. Note
  bounded operational caveats in `valid with caveats`—or skip them.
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

- **Controls, split contract, and ceilings:** Does every arm share the same
  budget, preprocessing, and train-val-selected corrections? Are `EXPLORATORY`
  tuning splits separated from reserved `CONFIRMATORY` splits, and does
  preflight avoid scoring confirmation examples? Can every arm reach the targets
  it is scored on?
- **Unit-of-generalization isolation & shortcuts:** Are splits isolated at the
  entity, group, session, franchise, or cohort level that the claim generalizes
  across? On bulk data/generation canaries, do raw outputs pass semantic
  grounding and non-content shortcut checks (not just schema/compiler pass)?
- **Provenance, spend cap, and fail-closed wiring:** Does the run execute from
  a clean git commit (with the pipeline script inside git, not out-of-tree),
  verify actual split, rubric, and fixed-config hashes against approved pins at
  startup, crash instead of silently using smoke/dummy fixtures, verify
  immutable model/adapter/embedder identities, and emit `receipt.json` plus
  inspectable post-preprocessing `(item_id, arm)` input/output links? On paid
  runs, does the released runner's spend accounting—including supported retries
  and resume—enforce the approved hard cap?
- **Model, truncation, and harness parity:** Are official model-card
  prompt/thinking/sampling settings verified from primary docs, are all
  truncation layers consistent end-to-end, and does the harness avoid masking
  genuine model failures?

## Post-Run Audit (Wins, Revised Comparisons, and Variant Kills)

For comparisons without a passing pre-run audit, or whose setup changed after
the pre-run audit, also check the applicable controls, split isolation,
shortcuts, and parity above against what actually ran.

Run every check that applies; cite exact file paths, row IDs, and commands:

1. **Receipt and provenance integrity.** Verify `receipt.json` exists,
   `git_sha` matches the measured code (and the script lived in git),
   split, rubric, and fixed-config hashes match their approved pins,
   `input_provenance == "declared_experimental"`, and no silent substitution
   occurred. For local weights and embedders, verify immutable revision or
   content identities against the declared arm, and on trained arms check
   `real_optimizer_steps > 0` and weight-delta / log-prob shift past serving
   precision; for hosted models or judges, check logged model/version IDs,
   sampling settings, and raw request/response logs, noting what remains
   unverifiable.
2. **Eval-code integrity and claim ceiling.** Check for self-referential score
   normalization without raw/baseline scores, dead metric functions never
   called, scope language exceeding actual `N`/seeds, and any claim exceeding
   its evidence source (e.g., synthetic or judge preference reported as proven
   real-world performance).
3. **Post-preprocessing input forensics.** Open actual serialized inputs fed to
   each arm (not only loader code). Check for duplicated/placeholder slots,
   leaked answers or pre-drafted targets inside prompts, broken formatting,
   hidden truncation, or arm-specific preprocessing skew.
4. **Verbatim / raw output inspection across all regimes.** Read full
   outputs—not opening excerpts—across **winners, losers, and ruled-out arms**:
   - On wins: catch metric inversion, target copying, format hacks, fabricated
     compiler-passing structure, or weak strawman controls.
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

If raw artifacts—or the run's own logs or runner code—identify a broken
baseline, silent substitution, leakage, missing raw evidence, uninterpretable
metric that affects the claim, or a reachable breach of the approved hard spend
cap on a paid run, that **blocks** the claim or launch. Never issue a clean or
caveated approval that leaves a fatal confound or spend-cap breach buried in
notes.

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

- **`valid`** — *Pre-run:* stage design, controls, splits, provenance, and
  receipt wiring support the planned claim. *Post-run:* receipt, inputs,
  outputs, and recomputed math support the claim (win, revised comparison, or
  kill) within stated bounds.
- **`valid with caveats`** — *Pre-run or post-run:* core claim holds; minor
  limitations or bounded operational caveats cannot flip the decision.
- **`needs evidence`** — missing design details, split/rubric pin, receipt,
  post-preprocessing artifacts, baseline sanity check, or noise-floor check
  prevents verification; blocks until supplied.
- **`confounded`** — reachable blocking defect invalidates the stage design or
  claim (win or kill), or breaches an approved hard spend cap on a paid run;
  blocks paid/confirmatory spend, promotion, reporting, or ruling out the arm
  until fixed and re-verified.
