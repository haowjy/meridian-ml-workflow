---
name: experiment-design
description: "Load when designing or building an AI/ML experiment, dataset split, training recipe, or evaluation harness: matched controls, clean-git & split-hash provenance, fail-closed inputs, compact receipts, realistic preflights, and domain checks."
user-invocable: false
model-invocable: false
metadata:
  type: reference
---

# Experiment Design

Design experiments so a win, a loss, and a surprise are each interpretable
without guessing. The consuming project's instructions and the declared research
question govern defaults; apply each check to the claim being tested. Verify
current model cards, chat templates, thinking switches, and library defaults
from primary docs or source before locking configs—never trust training-cutoff
memory.

## Hypothesis, Controls, and Split Contract

Record in the stage brief before running:

- **Hypothesis and mechanism:** what change is tested and why it should move the
  target behavior (not only a proxy score).
- **What each metric proves (claim ceiling):** state the evidence source for
  every reported outcome (ground truth, LLM/automated judge, synthetic or
  self-supervised proxy, simulation, or blind human eval) and what it cannot
  prove on its own.
- **Split boundaries:** declare `EXPLORATORY` vs `CONFIRMATORY`
  (`/research-workflow`), the allowed tuning split, and the reserved
  confirmation split.
- **Matched controls and ceilings:** vary one meaningful axis per comparison.
  Match compute, token/step budget, preprocessing, and train-val-selected
  post-hoc corrections (temperature, thresholds, popularity scaling) across
  arms. Compute and report each arm's upper bound alongside its score (pool
  coverage, answer cap, truncation rate).
- **Don't mask model failures in the harness:** leave genuine model failures in
  to be scored rather than adding unapproved retry loops, loop-breakers, or
  extra nudges; fix only real harness bugs.
- **Win, kill, and stop rules:** state what clears the noise floor (multi-seed
  or bootstrap variance), what secondary or general-capability regressions veto
  a keep, and what stops the run before seeing results.

## Tune Before Judging a Trained Arm

A failed run at one untested setting says nothing about the idea. Before a
training comparison that could promote or rule something out:

1. **Look settings up:** find published values for this model family, method, and
   data size (learning rate, batch size, schedule, adapter rank, algorithm) and
   cite them in the brief. Never start from memory or a library default.
2. **Prove it can learn:** overfit a tiny batch, or for RL take one update and
   check that the served policy moves beyond repeat-run noise and toward the
   rewarded samples. If no reasonable learning rate does this, look for a bug
   before sweeping further.
3. **Sweep small and capped:** start with 3-5 learning rates on short runs, on
   the tuning split only. Add another setting only when it could change the
   conclusion. Give the top two a longer run when they are close, since short
   runs can favor the wrong rate.
4. **Tune every arm equally:** give the baseline the same tuning budget.
5. **Lock, then compare:** freeze the chosen settings before the real comparison
   and keep the sweep results with the run. A sweep picks settings; it never
   shows that the model improved.

Skip the sweep for evaluation-only work, faithful repeats of a published recipe,
and plumbing checks.

## Clean-Git Provenance, Split Pinning, and Fail-Closed Inputs

- **Put audited scripts in git:** Pipeline, training, and evaluation scripts
  that produce audited datasets or results belong in version control (never
  out-of-tree scratch/work scripts that invalidate `git_sha`), and measured runs
  execute from a clean git commit.
- **Freeze and verify data and protocol—not shared package globs:** Before
  running, pin content hashes of the **split files, rubrics, and fixed protocol
  config**, and have the runner verify the actual bytes against those approved
  pins at startup and stop on mismatch. Do not SHA-256 pin broad globs of shared
  source `*.py` files in a manifest validator: git already hashes code, and
  pinning package files blocks `/structure-rethink` cleanup and breaks unrelated
  merges.
- **Fail closed on missing inputs:** Crash when a declared model, embedder, or
  dataset fails to load instead of silently falling back to dummy, random, hash,
  or placeholder fixtures. If smoke fixtures are explicitly enabled for a test,
  stamp the run and output directory `smoke_fixture` so it cannot enter real
  comparisons.

## Compact Harness Receipt (`receipt.json`)

Have the runner script—never agent prose—write a small `receipt.json` beside
each run's outputs:

- `run_id`, timestamp, `git_sha` (clean), exact command, config path/hash, and
  `split_status`
- dataset, split, and rubric paths + hashes (plus `input_provenance`:
  `declared_experimental` vs `smoke_fixture`)
- model, adapter, and embedder identity:
  - *local weights/embedders:* record each loaded model, adapter, and
    embedder's immutable revision or content identity (not a mutable `latest/`
    path) and verify it against the declared arm; for trained arms, also verify
    `real_optimizer_steps > 0` and that weights actually moved past serving
    precision (see `resources/llm-and-rl.md`)
  - *hosted APIs/judges:* requested and returned model/version IDs, provider
    fingerprint if exposed, sampling settings, and raw request/response logs
    (note what remains unverifiable)
- seed(s), `requested` / `completed` / `truncated` item counts, hardware/runtime
  note, duration, and raw log/output paths
- **Inspectable post-preprocessing link:** map each `(item_id, arm)` to the
  exact post-preprocessing input and full output fed to/emitted by the model,
  saving representative examples (including failures and truncations) for audit.

## Realistic Preflight and Recoverability

Before a long or paid job, run one short (<5 min) non-confirmation preflight on
representative real inputs (verifying confirmation paths exist without scoring
or inspecting confirmation examples):

1. real inputs load cleanly and post-preprocessing inputs/outputs +
   `receipt.json` write cleanly,
2. target sequence lengths/batch sizes clear real VRAM/memory limits and live
   serving flags/reserves (e.g., thinking/answer token reserves) behave as
   expected,
3. remote storage/auth/resume paths work on the real environment, and for trained
   arms loss moves and updates clear serving precision.

Make long jobs resumable from saved checkpoints, and verify exact resume
(optimizer, scheduler, RNG, weights) on a tiny run before trusting a long cloud
job.

## Domain Resources

Open the matching resource before finalizing a design in that area:

- Dataset construction, splits, deduplication, or shortcut controls: `resources/data-and-splits.md`
- LLM fine-tuning, RL, post-training, LLM-as-a-judge, or human blind checks: `resources/llm-and-rl.md`
- Image, vision, diffusion, video, VLM, or medical-imaging work: `resources/image-and-multimodal.md`
