---
name: experiment-design
description: "Load when designing or building an AI/ML experiment, dataset split, training recipe, or evaluation harness: matched controls, frozen manifests, fail-closed provenance, Experiment Receipts, and domain checks."
model-invocable: false
metadata:
  type: reference
---

# Experiment Design

Design experiments so a win, a loss, and a surprise are each interpretable
without guessing. The consuming project's instructions and the declared
research question govern defaults; apply each check to the claim being tested.
Encode validity guards in harness code and manifests first—prose rules alone
fail under optimization pressure.

## Hypothesis, Controls, and Split Contract

Record in the stage brief before running:

- **Hypothesis and mechanism:** what change is tested and why it should move
  the target behavior (not only a proxy score).
- **Evaluation type and claim ceiling (per reported outcome):** declare the
  evidence source and claim ceiling for each reported outcome—for example,
  `real_gt` (dataset ground truth → performance on the tested population and
  protocol), `model_judge` (automated/LLM judge → judge preference within
  demonstrated calibration and transfer bounds), `synthetic_proxy`
  (model-generated reference → proxy consistency only), `self_supervised_proxy`
  (relative movement only), `simulation_only` (qualified in-simulation claim),
  or `human_eval` (subject to blind protocol and inter-rater stats). Name the
  source explicitly when a study mixes outcomes or uses another evaluation type.
- **Split status and boundaries:** declare `EXPLORATORY` vs `CONFIRMATORY`,
  the allowed tuning/dev split, and the separately reserved confirmation split.
  Adaptive search runs strictly on exploratory splits; `CONFIRMATORY` runs the
  locked protocol once with zero adaptive retries or selection on its outputs.
- **Matched controls:** vary one meaningful axis per comparison. Match compute,
  token/step budget, preprocessing, and post-hoc corrections (popularity
  scaling, logit temperature, threshold selection) across arms. Choose free
  hyperparameters and checkpoints strictly on train-validation folds, never on
  the reported dev or confirmation split.
- **Ceilings:** compute and report each arm's upper bound alongside its score
  (candidate-pool coverage, answer cap, truncation rate).
- **Don't mask model failures in the harness:** when training or evaluating a
  model, leave genuine model failures in to be scored rather than adding
  unapproved retry loops, loop-breakers, or extra nudges; fix only real
  harness bugs.
- **Proxy scope:** when a run uses a smaller, quantized, or reduced proxy that
  differs from the declared deployment or study target, label it a plumbing
  check and state explicitly what transfers.
- **Win, kill, and stop rules:** state what clears the noise floor (multi-seed
  or bootstrap variance), what secondary or general-capability regressions veto
  a keep, and what stops the run before seeing results.

## Frozen Reference Manifest

Freeze a content-hash manifest (SHA-256 of evaluation scripts, rubrics, split
files, and fixed protocol config) before running. Keep frozen paths separate
from tunable recipe code, and have the harness verify the actual bytes against
the reference manifest on startup and fail closed on mismatch.

## Authorized Inputs vs. Fail-Closed Smoke Guards

Separate **authorized experimental inputs** (including intentional synthetic
training corpora explicitly declared by the protocol) from **unintended test
substitutions or smoke fixtures** (hash/random embeddings, dummy placeholders,
duplicated fallback slots, uncalibrated mock judges):

- Require positive provenance allowlists for declared models, embedders, and
  datasets so load failures crash instead of silently degrading.
- Reject smoke/placeholder fixtures by default (`allow_smoke_fixtures=False`).
  When explicitly opted in, stamp the run and output directory as
  `smoke_fixture` so it cannot enter an official comparison.

## Harness-Emitted Experiment Receipt and Inspectable Artifacts

Have the runner script—never agent prose—write a machine-generated receipt
(e.g., `receipt.json` plus a printed provenance header above any summary table)
beside every run's outputs:

- `run_id`, timestamp, exact command, config path/hash, `split_status`
  (`EXPLORATORY` vs `CONFIRMATORY`), and `eval_type`
- `git_sha`, dirty-tree status, `frozen_manifest_ref_hash`, and
  `frozen_manifest_observed_hash` (must match)
- `input_provenance` (`declared_experimental` vs `smoke_fixture`), dataset and
  split paths/hashes, and duplicate-input plus required-field/slot coverage
  stats where structured inputs are assembled
- model, adapter, and embedder identity:
  - **accessible weights:** verify content hashes (`model_init_hash` matches the
    frozen model hash in the reference manifest for inference arms;
    `model_init_hash != model_final_hash` and `real_optimizer_steps > 0` for
    trained arms),
  - **hosted models or judges without accessible weights:** record requested and
    returned model/version IDs, provider fingerprint if exposed, sampling
    settings, and raw request/response evidence; state what remains
    unverifiable and never claim frozen-weight equivalence from an API string
- seed(s), requested vs completed vs truncated item counts, hardware/runtime
  fingerprint, wall-clock duration, and raw output/log paths
- **Inspectable post-preprocessing link:** map each `(item_id, arm)` to the
  exact post-preprocessing input and full output fed to/emitted by the model
  (or deterministic reconstruction plus an execution-time digest), saving
  representative inspectable examples—including failed and truncated items—for
  audit under the project's data-handling rules.

## Preflight Sniff Test and Recoverability

Before launching a long or paid job, run one short (<5 min) preflight using
**representative authorized non-confirmation inputs** (verify the confirmation
path and manifest hash without scoring or inspecting reserved confirmation
examples before the locked run):

1. authorized inputs load cleanly and inspectable post-preprocessing artifacts save,
2. frozen-manifest check, primary readout, and receipt emit cleanly,
3. for trained arms, loss moves and parameter updates clear the serving dtype's
   relative rounding floor (e.g., `‖ΔW‖ / ‖W‖` well above bf16's `~4e-3` floor;
   see `resources/llm-and-rl.md`).

Make long jobs resumable from saved checkpoints, and verify exact resume
(optimizer, scheduler, RNG, weights) on a tiny run before trusting a long cloud
job.

## Domain Resources

Open the matching resource before finalizing a design in that area:

- Full lever/knob audit and verifying current assumptions before locking config: `resources/levers-and-knobs.md`
- Dataset construction, splits, deduplication, or shortcut controls: `resources/data-and-splits.md`
- LLM fine-tuning, RL, post-training, or LLM-as-a-judge evaluation: `resources/llm-and-rl.md`
- Image, vision, diffusion, video, VLM, or medical-imaging work: `resources/image-and-multimodal.md`
