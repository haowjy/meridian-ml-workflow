# meridian-ml-workflow

An AI/ML research workflow layered on `meridian-dev-workflow`: a `research-lead` for
experiment tracks, a `research-tech` (the ML equivalent of `coder` for fail-closed
harnesses, datasets, fixed ablations, and exploratory sweeps), a read-only
`research-reviewer` for independent experimental-validity audits, and three focused skills
covering research lifecycle, unconfounded experiment design, and adversarial audits.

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
  Domain-specific ML checks live in triggered `resources/` files (`data-and-splits.md`,
  `llm-and-rl.md`, `image-and-multimodal.md`) and yield to the consuming project's
  declared protocol.

## Watching

- **Audit-loop simplification & `sweeper` cadence (28 Dec 2026):** On the next real multi-track ML research runs:
  1. Pre-run `research-reviewer` gates fire only for paid spend, bulk-generation canaries, and locked `CONFIRMATORY` runs, stay scoped to the released stage, and stop after 2 rounds (`/structure-rethink` or escalation instead of 10+ round spirals or silent breakouts after `fix first`).
  2. `research-reviewer` catches real confounds without blocking on forged-receipt / malicious-caller tampering or contrived heuristic-verifier fuzzing, and `reviewer` runs once before PR merge instead of duplicating `research-reviewer` on every experiment edit.
  3. Clean-git + split/rubric-hash provenance replaces broad `*.py` SHA-256 manifest globs so `/structure-rethink` can delete dead code before merge and audited scripts live in git (not `work/`).
  4. `research-lead` delegates edit/run loops to `research-tech`, runs small real-data canaries before scaling or hardening, and spawns `sweeper` at milestones and before closing/archiving tracks.
  5. Pre-run audits end in `ready` or `fix first`, `confounded` appears only on finished runs and names the alternative explanation or the bad rows, and cost problems sit under their own heading.
  6. Audits of a scorer replay real outputs before inventing inputs. Watch for a training-reward shortcut waved through as a "known limit".
  7. Trained arms get researched settings and a small capped sweep before a verdict, without the user having to ask. Watch for open-ended sweeps, and for a sweep reported as an improvement.
  8. Watch for under-auditing `$0` exploratory runs that later get promoted without a post-run audit, or `research-tech` missing adaptive-search discipline now that `experiment-loop` is folded into `research-workflow`.
