# Watching (Unverified Behavioral Checks)

Unverified behavioral checks for `meridian-ml-workflow`. Remove an item once
real runs confirm it holds reliably; fix the prompt first if a run breaks it.

- **Audit-loop simplification & `sweeper` cadence (28–30 Dec 2026):** On upcoming multi-track ML research runs:
  1. Pre-run `research-reviewer` gates fire only for paid spend, bulk-generation canaries, and locked `CONFIRMATORY` runs, stay scoped to the released stage, and stop after 2 rounds (`/structure-rethink` or escalation instead of 10+ round spirals or silent breakouts after `fix first`). *(2-round cap confirmed once in a real run; still watching pre-run scope and silent breakouts.)*
  2. `research-reviewer` catches real confounds without blocking on forged-receipt / malicious-caller tampering or contrived heuristic-verifier fuzzing, and `reviewer` runs once before PR merge instead of duplicating `research-reviewer` on every experiment edit.
  3. Clean-git + split/rubric-hash provenance replaces broad `*.py` SHA-256 manifest globs so `/structure-rethink` can delete dead code before merge and audited scripts live in git (not `work/`).
  4. `research-lead` delegates edit/run loops to `research-tech`, runs small real-data canaries before scaling or hardening, and spawns `sweeper` at milestones and before closing/archiving tracks.
  5. Pre-run audits end in `ready` or `fix first`, `confounded` appears only on finished runs and names the alternative explanation or the bad rows, and cost problems sit under their own heading.
  6. Audits of a scorer replay real outputs before inventing inputs. Watch for a training-reward shortcut waved through as a "known limit".
  7. Trained arms get researched settings and a small capped sweep before a verdict, without the user having to ask. Watch for open-ended sweeps, and for a sweep reported as an improvement.
  8. Watch for under-auditing `$0` exploratory runs that later get promoted without a post-run audit, or `research-tech` missing adaptive-search discipline on exploratory sweeps.
- **Cascades, handoffs, scratch hygiene, RL logging, and plain-English spot checks (31 Dec 2026):** On the next ML tracks:
  1. `experiment-design` and `experiment-audit` stay off `/` menus while `research-lead` resolves `research-workflow`'s cascaded `load`/`available` skills cleanly and reaches `/atlas`, `/prior-art`, `/autopilot`, and `/im-going-to-sleep` when relevant.
  2. Independent experiment tracks the user may steer are handed off via `/handoff` instead of spawned as opaque background `research-lead`s; throwaway dumps/scripts land in scratch (not `work/`) and are passed to `sweeper` before cleanup.
  3. RL/LLM harnesses give generous `max_tokens`, log truncation/unclosed-`<think>`/parse-failure rates, prompt-group variance, and separate sampler vs. trainer/ref logprobs; leads inspect flagged trajectories and shared causes before tweaking recipes.
  4. Spot checks lead with plain-English readouts via `/atlas` or the project's viewer, and blind reads stay near ~5 full items + prompt with no rubric jargon or arm leaks, reading notes before counts.
- **Principal Investigator, `/research-waves`, and audit/model discipline (2 Jan 2027):** On the next multi-track research program:
  1. `principal-investigator` stays at agenda/synthesis altitude (scouting with `web-researcher`/`source-researcher` around concrete questions, handing off 2–4 autonomous `research-lead` tracks per wave, never re-verifying child raw hashes/files or running mid-track release sign-offs) and pauses for human direction when a wave closes unless authorized to continue.
  2. Handed-off `research-lead` sessions run autonomously within their brief's budget and deterministic resource checks, reporting back in ≤10 lines + report path on finish or hard exceptions only.
  3. `research-lead` skips pre-run audits on `$0` exploratory probes, runs a single `research-reviewer` per required gate without overriding project/user model policy toward hardcoded families, and skips `sweeper` on trivial dead-end probes.
