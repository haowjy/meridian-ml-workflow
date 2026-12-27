# Changelog

Caveman style. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [Unreleased]

## [0.1.1] - 2026-12-27

- `research-lead`, `research-tech`, `research-reviewer`: `when` notes only where they change which model to pick, now that `meridian spawn subagents` prints them.

## [0.1.0] - 2026-12-26

- Initial `meridian-ml-workflow` package layered on `meridian-dev-workflow`:
  - Agents: `research-lead` (primary AI/ML research track lead), `research-tech` (ML research engineer building fail-closed harnesses/datasets and executing fixed ablations or bounded exploratory loops), `research-reviewer` (read-only adversarial scientific auditor for pre-run design/data and post-run win/kill gates).
  - Skills: `/research-workflow` (with `resources/frontier-scouting.md`), `/experiment-design` (with `resources/levers-and-knobs.md`, `resources/data-and-splits.md`, `resources/llm-and-rl.md`, `resources/image-and-multimodal.md`), `/experiment-audit` (with `resources/llm-and-rl.md`, `resources/image-and-multimodal.md`), and `/experiment-loop`.
