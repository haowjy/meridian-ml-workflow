# LLM, Fine-Tuning, and RL Experiment Design

Open when designing LLM evaluations, SFT/LoRA training, RL/GRPO runs, or
LLM-as-a-judge pipelines. Apply each check where it matches the declared
training or evaluation protocol.

## Model-Card Prompt, Thinking, and Sampling Discipline

Before running evals, rollouts, or training on any model, verify its official
chat template, thinking-mode switch, stop tokens, and sampling defaults
(`temperature`, `top_p`, `top_k`, penalties, `reasoning_effort`) from primary
model cards and `generation_config.json`. Never copy defaults across model
families (for example, greedy `T = 0` degrades some thinking models into
repetition loops, and `generation_config.json` may carry thinking-mode defaults
even when thinking is disabled).

## Tokenization, Loss Masks, and Precision

- **Keep sampled rollout token IDs in RL:** avoid re-tokenizing sampled text;
  append environment/tool outputs as template-owned masked tokens (`mask = 0`)
  and verify token-prefix stability before training.
- **Exclude injected structural/stop tokens from policy KL** so forced close
  tags do not spike KL.
- **Verify trained updates survive serving precision:** for LoRA or low-bit
  runs, check `‖ΔW‖ / ‖W‖` against bf16 rounding (~`4e-3` relative) and measure
  base-vs-adapter log-prob shifts on the checkpoint's own replies after the
  first save. A low training KL or changed tensor hash does not prove the
  policy moved.
- **Match early stopping to the target objective:** stop on patience rather
  than calling an epoch cap a plateau; on multi-source objectives where rare
  sources matter equally, select checkpoints on the unweighted macro mean
  rather than letting the largest corpus dominate.

## Rollout Budgets, Run Logging, and Overlong Masking

- **Give generous completion budgets and log parse failures:** Profile uncapped
  completion and reasoning-token distributions on a small sample before setting
  turn/episode caps so `max_tokens` does not silently truncate reasoning models.
  Log exact truncation (`finish_reason=length`) and parse-failure rates
  (unclosed `<think>`, malformed tool calls) every step.
- **Save what cannot be recovered after the run:** Record full turns, thinking
  traces, tool arguments and results, reward components, sampling settings,
  per-prompt-group variance (`mixed` vs. `all pass` / `all fail`), and sampled
  token IDs with sampler logprobs kept separate from trainer and reference
  logprobs.
- Watch overlong filtering (`mask_truncated_turns = true`): masking truncated
  episodes out of the loss hides runaway tool or reasoning loops from negative
  gradient. Track truncation rate every step; where multi-step collapse is a
  risk (unless running an explicit no-KL control), guard against runaway loops
  with KL regularization and explicit truncation penalties.
- Watch length collapse and register spillover: choose advantage normalization
  and prompt mixes that preserve target length and non-target registers, and
  track before/after general-capability deltas against the base model.

## LLM-as-a-Judge and Reward Design

- **Calibrate before labeling or RL:** check raw verdict distributions (label
  collapse, position/order bias via forward+reversed swap averaging, and
  sibling rollout saturation `Sat%` + `Std P` on the actual policy family).
  Where sibling saturation hurts RL gradients and the protocol permits judge
  calibration, tune logit temperature `T_cal` strictly on validation.
- **Match judge capacity and family:** tiny frozen reward encoders easily fail
  or induce length collapse against much larger writers; cross-family judging
  reduces self-preference but still needs per-pair saturation checks.
- **Test RL judges and reward filters before training:** run pre-RL adversarial
  and benign-formatting probes (empty output, stripped punctuation, token-leak
  gibberish, template stubs, benign typography shifts). Before launching RL,
  dry-run the reward and any deterministic Layer-0 vetoes on the actual training
  prompt mix to confirm false vetoes do not dominate advantage share (for
  example, length minimums firing on short edit/trim tasks).
- **Check every truncation layer end-to-end:** verify char caps, prompt builders,
  and tokenizer `max_seq_len` left/right truncation together so prompts or
  passages are never silently clipped inside one layer while another looks
  uncapped. Score full outputs, not opening excerpts, and select judge
  checkpoints on free-running swap-debiased validation metrics (AUC / calibrated
  NLL) rather than teacher-forced `eval_loss` alone.
- **Schema/compiler pass does not prove semantic grounding:** when extraction or
  generation prompts require rich structure (relations, beliefs, citations,
  spatial links), audit passing outputs on a small canary for fabricated edges
  or pretraining-memory leaks before scaling up.
- **Keep an external anchor:** a benchmark written from the same taxonomy as
  training tasks can prove the policy moved, never that it improved.

## Human Blind Checks

When a result rests on taste or an automated scorer and arm labels would bias
judgment:

- **Keep it small and unbiased:** Draw about 5 full items at random from raw run
  logs (never reserved `CONFIRMATORY` items); humans stop early and notes repeat
  after a handful. Show the full output alongside the real prompt/input—never
  short excerpts—and match rendering settings across sides with filenames,
  titles, and legends stripped of arm names.
- **Frame plainly without jargon or leaks:** State at the top what is being
  compared and what the answer decides, with one plain question free of rubric
  jargon ("Which would you keep?" rather than "novelty" or "coherence").
  Separate distinct axes only when needed, include **"Both bad / Neither"** and
  a notes box, and keep arm names, scores, and expected outcomes out of the page
  and chat until the read ends.
- **Read notes before counts:** Shared flaws on both sides point at the prompt,
  data, or harness and matter more than which side won. Accept partial reads and
  never report a small spot check as a win rate.
