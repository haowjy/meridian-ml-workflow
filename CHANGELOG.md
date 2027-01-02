# Changelog

Caveman style. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [Unreleased]

## [0.3.3] - 2027-01-02

### Changed

- `research-lead` skill now nudges mid-chat callers toward a separate primary `research-lead` session via `/handoff` while keeping inline execution when already in `research-lead` or requested. ([#3](https://github.com/haowjy/meridian-ml-workflow/pull/3))

## [0.3.2] - 2027-01-02

### Added

- `principal-investigator` primary agent and `mode-shift` skill for multi-track AI/ML research coordination without code or experiment execution. ([#2](https://github.com/haowjy/meridian-ml-workflow/pull/2))
- `research-waves` method skill for bounded parallel research waves, mission-command handoffs, exception-only handbacks, and between-wave synthesis. ([#2](https://github.com/haowjy/meridian-ml-workflow/pull/2))
- `research-lead` `mode-shift` skill so `agents/research-lead.md` is a thin wrapper and `/research-lead` runs inline with its cascades. ([#2](https://github.com/haowjy/meridian-ml-workflow/pull/2))

### Changed

- `research-lead`, `research-reviewer`, and `research-workflow` to respect project/user model policy, default to a single `research-reviewer`, skip pre-run audits on `$0` probes and `sweeper` on trivial dead ends, and count orchestration as quota spend. ([#2](https://github.com/haowjy/meridian-ml-workflow/pull/2))

## [0.3.1] - 2026-12-31

### Added

- RL/LLM logging contract (full turns, thinking, tool args/results, parse flags, prompt-group variance, separate sampler vs. trainer/ref logprobs), generous `max_tokens` guidance, trajectory-first inspection, and tightened ~5-item plain-English blind checks. ([#1](https://github.com/haowjy/meridian-ml-workflow/pull/1))
- shared prompt-package PR checks, auto-release workflow, PR/issue templates, and moved `Watching` out of `AGENTS.md` into `docs/watching.md`. ([#1](https://github.com/haowjy/meridian-ml-workflow/pull/1))

### Changed

- hide `experiment-design` and `experiment-audit` from `/` menus, cascade shared skills (including `atlas` and `prior-art`) through `research-workflow` and `experiment-design` through `experiment-audit`, and wire `browser`, `autopilot`, and `im-going-to-sleep` into `research-lead`. ([#1](https://github.com/haowjy/meridian-ml-workflow/pull/1))
- `research-lead` hands off independent experiment tracks the user may steer via `/handoff` instead of spawning opaque background leads, passes scratch folders to `sweeper`, and keeps throwaway scripts/dumps in runtime scratch instead of `work/`. ([#1](https://github.com/haowjy/meridian-ml-workflow/pull/1))

### Removed

- three redundant resource files (`experiment-audit/resources/{llm-and-rl,image-and-multimodal}.md`, `research-workflow/resources/frontier-scouting.md`), `Optional High-Stakes Kill-Argument Mode`, and cross-file repetition across `research-lead.md`, `experiment-audit`, and `data-and-splits.md`. ([#1](https://github.com/haowjy/meridian-ml-workflow/pull/1))

## [0.3.0] - 2026-12-30

- Move to `meridian-dev-workflow` 0.41 (`>=0.41.0, <0.42.0`), which brings `meridian-base` 0.36, and require Mars `>=0.56.14` as both do.
- `research-lead`, `/research-workflow`: spawn `sweeper` for milestone capture, the new name of `kb-lead`.
- `/experiment-audit`, `/research-workflow`: pre-run audits now end in `ready` or `fix first`; `valid`, `valid with caveats`, `needs evidence` and `confounded` are for finished runs only. Cost and safety problems get their own heading: a spend-cap breach still holds a launch, never the verdict on a result.
- `/experiment-audit`: replay scorers on real outputs before inventing inputs. Invented counterexample blocks only if real outputs show it or a training reward could teach it.
- `/experiment-design`: new "Tune Before Judging a Trained Arm": look settings up, prove it can learn, small capped sweep, same tuning budget for the baseline, then lock. Fills the hole left when 0.2.0 deleted `levers-and-knobs.md`.
- `/experiment-audit`: untuned trained arm can't be ruled out, only "did not work at these settings".

## [0.2.0] - 2026-12-28

- Remove `/experiment-loop` (fold bounded exploratory iteration into `/research-workflow`, requiring clean commits per measured attempt and escalating plateaus to the lead) and delete duplicate `experiment-design/resources/levers-and-knobs.md`.
- Narrow pre-run `research-reviewer` gates to paid work (including paid preflight), bulk-generation canaries, and locked `CONFIRMATORY` runs, scoped to the released stage with a 2-round pre-run cap before `/structure-rethink` or escalation; separate `reviewer` (once before PR merge) from `research-reviewer`.
- Calibrate `/experiment-audit` against forged-receipt / malicious-caller and toy-fuzzing threat models while keeping reachable confounds and paid spend-cap breaches blocking, and require post-run audits to verify controls/isolation/shortcuts on ungated runs.
- Replace broad `*.py` SHA-256 manifest globs and 23-field receipt boilerplate with clean-git provenance (scripts in version control), startup-verified split/rubric/config pins, immutable model/adapter/embedder identities, and a compact `receipt.json`.
- Add canary-before-scale/hardening, milestone `kb-lead` capture (replacing the competing 3-layer research-memory table), RL dry-run veto/truncation/semantic-grounding and human blind-check rules (`experiment-design/resources/llm-and-rl.md`), and bump `meridian-dev-workflow` floor to `>=0.38.17` for `/structure-rethink`.

## [0.1.1] - 2026-12-27

- `research-lead`, `research-tech`, `research-reviewer`: `when` notes only where they change which model to pick, now that `meridian spawn subagents` prints them.

## [0.1.0] - 2026-12-26

- Initial `meridian-ml-workflow` package layered on `meridian-dev-workflow`:
  - Agents: `research-lead` (primary AI/ML research track lead), `research-tech` (ML research engineer building fail-closed harnesses/datasets and executing fixed ablations or bounded exploratory loops), `research-reviewer` (read-only adversarial scientific auditor for pre-run design/data and post-run win/kill gates).
  - Skills: `/research-workflow` (with `resources/frontier-scouting.md`), `/experiment-design` (with `resources/levers-and-knobs.md`, `resources/data-and-splits.md`, `resources/llm-and-rl.md`, `resources/image-and-multimodal.md`), `/experiment-audit` (with `resources/llm-and-rl.md`, `resources/image-and-multimodal.md`), and `/experiment-loop`.
