# LLM, Fine-Tuning, and RL Audit Traps

Open when auditing an LLM evaluation, SFT/LoRA training run, RL/GRPO run, or
LLM-as-a-judge result. Scope checks to what bears on the declared protocol and
claim.

## Concrete Failure Shapes to Probe

Run read-only inline inspection scripts over raw JSONL/logs/checkpoints to
falsify the claim against each applicable failure mode:

- **Scalar metric inversion:** inspect verbatim outputs for arms with low
  perplexity or high mechanical reward. Confirm the "better" score does not
  come from echoing prompt tags, repeating templates, shrinking length, or
  omitting difficult content.
- **Zero-update / bf16-vanished adapters (trained arms):** check
  `real_optimizer_steps > 0`, `‖ΔW‖ / ‖W‖` vs bf16 precision (`~4e-3`), and
  base-vs-adapter log-prob shift on the checkpoint's own replies. Flag any
  trained arm that behaves identically to base or silently substitutes a
  pre-trained instruct checkpoint.
- **Prompt / target leakage:** read post-preprocessing serialized prompts sent
  to each arm. Check whether an upstream model pre-drafted answers or target
  text into the input, or whether the prompt included the expected output.
- **Judge shortcuts and calibration collapse:**
  - Check raw verdict distribution (all-yes/all-no, slot/position bias across
    forward vs reversed orders, discrete logit-grid artifacts).
  - Check sibling saturation (`Sat%`, `Std P`—near-0/1 verdicts or collapsed
    score spread) on the actual writer family.
  - Check whether one easy slice inflates overall accuracy while hard slices
    sit near chance.
  - Where a judge drives RL or measures craft rather than formatting, check
    benign typography sensitivity (curly vs straight quotes, whitespace,
    dividers) and adversarial probes (empty output, stripped punctuation,
    template stubs).
- **Survivorship and truncation bias:** compare completion and truncation rates
  across arms. A weaker arm that fails or truncates early on hard tasks can
  show artificially *fewer* downstream violations than a stronger arm that
  finishes them.
- **Length bias, register spillover, and constraint drops:** compare median and
  p95 output lengths, formatting drift, general-capability deltas, and explicit
  prompt constraints (POV, tense, format, non-target registers) on full
  outputs—not opening excerpts.
- **Model-card and harness parity:** verify chat template, `enable_thinking` /
  `reasoning_effort`, stop tokens, and sampling parameters actually executed
  against primary docs, and confirm the harness did not mask model failures
  with unapproved retries or nudges.
- **Evaluation contamination and overfitting:** check cross-split n-gram or
  shingle overlap, recurring synthetic names or template markers, and whether
  eval prompts leaked into synthetic training data.
