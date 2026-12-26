# Frontier ML Scouting and Hypothesis Transfer

Open when scouting new research directions, checking the current frontier
before locking an approach, or comparing a verified surprise against outside
work. For search mechanics (paper APIs, X, Reddit, HN, and saving raw sources),
use `/research-web` (`resources/literature-review.md`,
`resources/model-behavior.md`, `resources/social.md`).

## Where ML Frontier Signals Surface

Check across layers—each surfaces different evidence on a different timeline:

- **Preprints and model/dataset releases:** arXiv (`cs.LG`, `cs.CL`, `cs.CV`,
  `cs.AI`), Hugging Face Daily Papers, model cards, `generation_config.json`,
  and dataset cards. Check actual eval splits, licenses, and code rather than
  leaderboard headlines.
- **Frontier lab technical reports, system cards, and engineering blogs:** read
  system cards, post-training reports, and alignment/eval disclosures closely—
  the *failure modes*, reward-hacking mitigations, data-filtering stages, and
  negative ablations labs disclose often reveal higher-leverage ideas than the
  headline architecture.
- **Working code, PRs, and issue trackers:** training, serving, and eval repos
  (e.g., TRL, Unsloth, vLLM, SGLang, diffusers, kohya-ss, veRL/OpenRLHF,
  lm-eval/lmms-eval) expose real hyperparameter recipes, precision/dtype bugs,
  and practical workarounds months before papers document them.
- **Practitioner channels (X, HN, ML subreddits, lab/indie blogs):** fastest
  source for empirical leads, negative results, failure post-mortems, and
  unpolished tricks. Always treat posts as leads: trace claims back to the
  primary repo, paper, or runnable check before building on them.

## Inferring Actionable Experiments from the Frontier

Do not copy a frontier recipe blindly or dismiss it only because you have less
compute. Extract the transferable mechanism:

1. **Separate mechanism from scale.** Ask what bottleneck the frontier result
   actually moved (data curation/de-confounding, objective or advantage shape,
   representation/state structure, inference-time search, verifier design) and
   whether that mechanism depends on frontier scale or transfers to smaller
   models, LoRA, or narrower budgets.
2. **Mine negative ablations and failure disclosures.** What a frontier team
   tried and dropped, what collapsed at step N, or what shortcut broke their
   verifier often saves weeks and points directly to a clean local test.
3. **Look for cross-modality and cross-domain transfer.** Strong ideas often
   land in one subfield before spreading—watch adjacent areas (vision/JEPA,
   diffusion/flow, RL/games, coding agents, systems/kernels, audio/multimodal)
   for mechanisms that address your current bottleneck.
4. **Search the opposite view and failure reports.** Before adopting a hyped
   method, look for failed reproductions, issue-tracker regressions, and
   narrowing conditions (dataset regime, base vs instruct, precision, eval
   leakage).
5. **Distill shortlisted mechanisms into probes.** For each mechanism worth
   pursuing after screening, name the exact mechanism borrowed, the transfer
   gap that could make it fail at your scale/data/metric, and the cheapest
   distinguishing probe that tests it locally.
