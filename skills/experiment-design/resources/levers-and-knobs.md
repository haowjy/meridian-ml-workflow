# Research Levers and Knobs

Open before locking a training, evaluation, data, or inference config so no
confounding knob is left on an unverified default. Scope the checklist to the
study's modality and mechanism rather than logging irrelevant fields.

## Verify Current Assumptions First

The **lever categories** below are durable; the **right values and recipes**
change across model releases, library versions, and new papers. Never trust
training-cutoff memory or copy defaults from an older model family:

- Check primary model cards, `generation_config.json`, library docs/source,
  issue trackers, and the project's own dated KB notes before locking settings.
- When a consequential choice rests on an unverified external assumption or
  recent recipe shift, flag it for the lead to scout from primary sources before
  locking the protocol.
- For settings that could change the comparison, match them across arms,
  predeclare how they vary, or narrow the claim to the combined treatment.
  Record actual settings in the receipt and verify consequential defaults
  against current primary sources.

## 1. Data, Splits, and Input Representation

Details and checks: `resources/data-and-splits.md`.

- **Split unit and isolation:** coarsest leaking unit (entity, story, speaker,
  patient, slide, site, acquisition date, repo), cross-split exact/near
  duplicates, and similarity-cluster collapse.
- **Composition and balance:** class/source/register weights, length and
  corruption balance, multi-family negatives, and metadata baselines.
- **Text / token boundary:** tokenizer version, special/stop tokens, chat
  template, thinking-mode switch (`enable_thinking`, `reasoning_effort`), and
  surface normalization.
- **Image / multimodal boundary:** decode integrity, EXIF orientation, channel
  count and color order (RGB vs BGR), bit depth, resize filter, codec parity,
  and aspect-ratio / letterboxing / bucketing.
- **Structured / composite inputs:** required-field/slot coverage,
  duplicate-input rates, and post-preprocessing serialization parity.

## 2. Model, Precision, and Optimization

- **Starting checkpoint:** base vs instruct/RLHF, architecture/MoE routing, and
  exact revision hash or hosted version ID.
- **Trainable surface:** full fine-tuning vs adapter/LoRA target modules, rank,
  alpha, dropout, frozen layers, or gating/routing modules.
- **Precision and numerical survival:** training vs serving dtype (`bf16`,
  `fp16`, `fp8`, `4-bit`/quantization), `‖ΔW‖ / ‖W‖` survival against serving
  precision, and base-vs-adapter log-prob shift on first checkpoint.
- **Optimization schedule:** optimizer choice, LR (note LoRA vs full-FT scale),
  warmup/decay schedule, effective batch size / grad accumulation, weight
  decay, gradient clipping, and random seeds.
- **Stopping and checkpoint selection:** patience vs epoch cap, selection
  metric (macro vs micro across sources; free-running val metric vs
  teacher-forced `eval_loss`), and verified exact resume (optimizer, scheduler,
  RNG, weights).

## 3. RL, Preference, and Judge Levers

Protocols and thresholds: `resources/llm-and-rl.md`.

- **Rollout sampling:** temperature, `top_p`, `top_k`, penalties,
  `reasoning_effort`, group size, and model-card greedy-decoding caveats.
- **Token and loss accounting:** preserving exact sampled token IDs, masking
  environment/tool turns, and excluding injected structural/stop tokens from
  policy KL.
- **Advantage and regularization:** advantage normalization, KL coefficient and
  reference policy, turn/episode token budgets, and truncation policy.
- **Reward and judge calibration:** judge family and capacity relative to the
  policy, order-swap debiasing, score saturation and spread on the target writer
  family, validation-fitted score calibration, adversarial/formatting probes,
  and deterministic pre-filters.

## 4. Diffusion, Vision, and Multimodal Levers

Protocols and checks: `resources/image-and-multimodal.md`.

- **Training dynamics:** noise/timestep schedule, timestep-binned loss,
  frozen-VAE latent scaling and dtype, and locked validation prompts before
  text-encoder caching.
- **Inference parity:** per-prompt deterministic seeding, scheduler/solver, step
  count, CFG scale, resolution, negative prompts, and compiled-graph/workflow
  patch integrity.
- **Measurement panel:** decomposed fidelity/alignment/artifact/memorization
  metrics, per-slice and worst-case spatial error maps, paired fixed-seed
  contact sheets, and image-ablated + order-swapped VLM judge checks.

## 5. Evaluation, Compute, and Comparison Parity

- **Ceilings and budgets:** candidate-pool coverage, answer/token caps,
  truncation rates, and matched compute/wall-clock/step budgets across arms.
- **Post-hoc adjustments:** threshold tuning, temperature scaling, or
  popularity/prior corrections selected strictly on train-validation folds and
  applied consistently across arms.
- **Scope and reporting:** full-output vs excerpt scoring, per-slice metrics
  and before/after general-capability deltas, multi-seed / bootstrap noise
  floor, and hardware/serving-engine parity (watch heterogeneous GPU speeds and
  hosted-endpoint nondeterminism even at `T = 0`).
