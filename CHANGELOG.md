# Changelog

Caveman style. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [Unreleased]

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
