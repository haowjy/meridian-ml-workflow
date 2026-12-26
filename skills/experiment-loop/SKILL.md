---
name: experiment-loop
description: "Load only for bounded adaptive search over an EXPLORATORY split inside a frozen-manifest boundary: single-variable attempts, insight-bearing failure logs, unbiased metric revision, and stagnation escalation."
model-invocable: false
metadata:
  type: mode-shift
---

# Experiment Loop

Use this skill only for bounded adaptive search over an **`EXPLORATORY`**
split. Fixed replications, prescribed multi-arm ablations, and `CONFIRMATORY`
evaluations run their locked protocol once under `/experiment-design` without
adaptive retries or loop mutations.

## 1. Verify the Loop Contract

Before editing or running anything, confirm the brief specifies:

- hypothesis or optimization objective,
- `split_status: EXPLORATORY`, the allowed tuning split and eval command, and
  the separately reserved `CONFIRMATORY` split (untouched and never queried by
  this loop),
- frozen reference content-hash manifest covering eval scripts, rubrics,
  splits, and fixed config,
- mutable recipe/code scope,
- verified baseline receipt to reuse (or instruction to capture baseline #0
  unmodified),
- primary metric, noise band, guardrail/secondary metrics, and simplicity
  tie-break rule,
- lead-owned budget, convergence/plateau threshold, whether assumption
  inversion is pre-authorized or escalates to the lead, and stop conditions,
- ledger and output directory path (surviving code reverts, preserving raw
  outputs for comparable attempts).

If any required item is missing, ambiguous, points the loop at confirmation
data, or incentivizes gaming the metric, stop and report the gap instead of
improvising.

## 2. Protect Frozen Manifests and Run Preflight

- Never edit frozen evaluation code, rubrics, reference manifests, holdout
  splits, or metric definitions. Confirm the harness verifies
  `frozen_manifest_observed_hash == frozen_manifest_ref_hash` before every
  measurement.
- Verify or run the matching non-confirmation preflight check from
  `/experiment-design` before long or paid execution. Stop and report if
  preflight fails.
- Reuse a verified matching baseline receipt when supplied; otherwise capture
  baseline #0 unmodified after preflight passes.

## 3. Iterate One Change at a Time

Before each attempt, read the rolling findings ledger (at the ledger path in
the brief) and record a brief pre-run note: the hypothesis tested, the
assumption it checks, and why prior failures do not already rule it out.

For each real attempt:

1. Change one meaningful variable inside the mutable scope and commit (or save
   a clean patch/diff) before running.
2. Execute within the per-attempt time/compute cap, redirecting bulky stdout to
   log files, and ensure the harness writes its Experiment Receipt and raw
   outputs.
3. Log the row and narrative entry **before** reverting anything: attempt ID,
   parent, commit/diff SHA, receipt and output paths, primary and secondary
   metrics, duration, status (`keep`, `discard`, `crash`, `thought`, plus any
   brief-defined status), and a **causal diagnosis of why** it improved,
   regressed, or failed. Never log bare numbers without diagnosis.
4. Decide in strict order against the pre-registered rules:
   - **Guardrails first:** if any guardrail or secondary veto metric regresses,
     **discard**.
   - **Primary vs. noise band:**
     - strictly better than current best by more than the noise band → **keep**
     - within the noise band (tie) → **keep** only if meaningfully simpler per
       the brief's simplicity rule, else **discard**
     - strictly worse than current best beyond the noise band → **discard**
   - **On discard:** revert only the mutable scoped files (or branch from the
     last keep); never run `git reset --hard` in a shared checkout.
   - **Crash / timeout:** fix an obvious typo/import once; on a fundamental
     failure (OOM, NaN divergence, missing dep), log the cause, revert, and
     move on. Repeated consecutive crashes stop the loop and escalate the root
     cause.
   - **Thought:** when analysis rules out a branch without spending compute,
     log it as `thought` with its reasoning.

## 4. Handle Plateaus and Assumption Inversion

When the loop hits the brief's stagnation/plateau criterion (consecutive
discards or flat global best across attempts):

- Inspect raw outputs of recent failures before proposing another tweak.
- List the core assumptions shared by recent attempts.
- If the brief pre-authorized assumption-inversion branching within scope,
  branch from baseline (or a distinct promising parent) and invert a core
  assumption; otherwise stop and escalate the assumptions list and proposed
  inverted branch to the lead.

## 5. Unbiased Metric Revision

If raw output inspection reveals the primary metric is flawed or inverted, stop
optimizing it immediately. Log concrete examples of mis-ranking and escalate to
the lead for a versioned metric revision.

When resuming under a revised metric, re-score the baseline and **every
comparable retained attempt—including prior discards—from preserved outputs**
so the old metric's selection bias is removed. Where outputs were not
preserved, mark the comparison unresolved and re-run the affected arms. Never
use confirmation data to select or tune the replacement metric.

## 6. Stop Conditions

Stop and report when any of these triggers:

- target metric, attempt cap, or compute budget is reached,
- brief's convergence/escalation threshold or strategy exhaustion is hit,
- a surprising jump, collapse, or metric anomaly requires `research-reviewer`,
- a candidate is ready for `CONFIRMATORY` audit (never query confirmation data
  or self-promote inside the loop).
