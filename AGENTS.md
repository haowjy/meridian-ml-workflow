# meridian-ml-workflow

An AI/ML research workflow layered on `meridian-dev-workflow`: a
`principal-investigator` for multi-track research programs, a `research-lead`
for single experiment tracks, a `research-tech` (the ML equivalent of `coder`
for fail-closed harnesses, datasets, fixed ablations, and exploratory sweeps),
a read-only `research-reviewer` for independent experimental-validity audits,
and six focused skills covering program direction, single-track research
leadership, wave coordination, research lifecycle, unconfounded experiment
design, and adversarial audits.

## Rules

- **`meridian-dev-workflow` (and transitively `meridian-base`) is always installed beside
  this package.** Use its engineering agents and skills directly instead of duplicating
  engineering workflow prose here.
- **Model names (`neon`, `astra`, `opus`, `kimi`, `glm`, `deepseek`, ...) come from
  `meridian-base-models`**, through `meridian-base`. Never define a `[models]` table here.
- **Keep all skills `model-invocable: false`** so harnesses that scope skills
  expose them only to the agents that list them in `load` or `available`. Put
  `user-invocable: false` on internal reference skills (`experiment-design`,
  `experiment-audit`) so `/` menus stay clean.
- **Keep the core domain-neutral.** Project-specific hardware, shared GPU locks, vendor
  billing rules, and account boundaries live in each consuming repo's `AGENTS.md` and KB.
  Domain-specific ML checks live in triggered `resources/` files (`data-and-splits.md`,
  `llm-and-rl.md`, `image-and-multimodal.md`) and yield to the consuming project's
  declared protocol.

## Watching

Unverified behavioral checks live in [docs/watching.md](docs/watching.md);
remove an item once real sessions confirm it holds reliably.
