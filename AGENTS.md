# meridian-ml-workflow

An AI/ML research workflow layered on `meridian-dev-workflow`: a `research-lead` for
experiment tracks, a `research-tech` (the ML equivalent of `coder` for fail-closed
harnesses, datasets, fixed ablations, and bounded iteration loops), a read-only
`research-reviewer` for independent experimental-validity audits, and four focused skills
covering research lifecycle, unconfounded experiment design, adversarial audits, and
bounded exploratory loops.

## Rules

- **`meridian-dev-workflow` (and transitively `meridian-base`) is always installed beside
  this package.** Use its engineering agents and skills directly instead of duplicating
  engineering workflow prose here.
- **Model names (`neon`, `astra`, `opus`, `kimi`, `glm`, `deepseek`, ...) come from
  `meridian-base-models`**, through `meridian-base`. Never define a `[models]` table here.
- **Keep all skills `model-invocable: false`** so Meridian Flow scopes them to the agents
  that list them in `load` or `available`.
- **Keep the core domain-neutral.** Project-specific hardware, shared GPU locks, vendor
  billing rules, and account boundaries live in each consuming repo's `AGENTS.md` and KB.
  Domain-specific ML checks live in triggered `resources/` files (`levers-and-knobs.md`,
  `data-and-splits.md`, `llm-and-rl.md`, `image-and-multimodal.md`) and yield to the
  consuming project's declared protocol.

## Watching

- **Initial release (`0.1.0`) — `research-lead`, `research-tech`, `research-reviewer`, and the four research skills:** On the first real ML/LLM/image research runs:
  1. `research-lead` requires passing `research-reviewer` verdicts (`valid` or `valid with caveats`) before major spend, promotion, headline claims, and variant kills, never substitutes self-review for an independent auditor, and loads `/dev-workflow` before repo implementation starts.
  2. `research-tech` separates build, preflight, and released execution, builds fail-closed harnesses with frozen-manifest hash checks and inspectable post-preprocessing input/output links, runs fixed replications without forcing `/experiment-loop` mutations, and restricts adaptive loops strictly to exploratory splits.
  3. `research-reviewer` runs read-only inline inspections on raw inputs, receipts, and verbatim/visual outputs directly, blocks claims on `confounded` or `needs evidence` findings, and stays clean on sound runs without over-defense busywork.
  4. Domain resources (`frontier-scouting.md`, `levers-and-knobs.md`, `data-and-splits.md`, `llm-and-rl.md`, `image-and-multimodal.md`) trigger when relevant, stay unread otherwise, and respect study-specific protocols (inference-only ablations, hosted endpoints, intentional synthetic-data studies, within-site vs cross-site splits).
