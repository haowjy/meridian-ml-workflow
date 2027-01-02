---
name: research-waves
description: "Working method for coordinating autonomous parallel research tracks in bounded waves: mission-command handoffs without mid-track permission loops, deterministic shared-resource locks, short exception-only handbacks, and scheduled between-wave synthesis with periodic coordinator rotation."
model-invocable: false
skills:
  available: [handoff]
metadata:
  type: method
---

# Research Waves

Coordinate parallel research tracks in **bounded waves** rather than a
continuous conveyor belt of micro-probes. Each track runs autonomously under
mission command; the coordinator synthesizes, cross-pollinates, and reallocates
only between waves.

## 1. Plan a Bounded Wave

- **2–4 deep, independent tracks per wave:** each track must answer a question
  that would promote, combine, or kill a direction. Batch related small
  questions into one track instead of launching a separate handoff per probe.
- **Count orchestration as real spend:** spawns, audits, and sweeps consume
  subscription quota even when local compute is `$0`. Do not launch unattended
  follow-on waves just to keep local hardware busy; pause for human direction
  once a wave closes unless the human explicitly authorized multi-wave
  continuation.

## 2. Hand Off with Mission Command

Give each track full upfront authority for its bounded scope in the `/handoff`
brief so it can finish without asking permission at every step:

- **Mission and boundaries:** the hypothesis or question, what stays fixed vs.
  open, explicit compute, API, and audit limits, win/kill/stop criteria, and
  where to write the report.
- **Deterministic shared-resource rules:** coordinate shared GPUs, servers,
  datasets, or branches through the project's live status checks and lock
  conventions (or serialize competing runs on the same resource when no lock
  convention exists) — never by making tracks request per-step launch,
  pilot-to-full, or close sign-off from the coordinator.
- **Exception-only handback contract:** tell every track to message the
  coordinator **only** when it finishes — in at most ~10 lines (verdict, key
  caveat, claim ceiling, report path; never hash dumps or play-by-play logs) —
  or when it hits a hard boundary outside its brief (paid spend, human blind
  read, blocking cross-track conflict).

## 3. Stay Hands-Off During the Wave

- **No polling or loop-back editing:** let active tracks run without status
  pings, mid-track approvals, or manager review loops over their prose. Repeated
  coordinator sign-off loops add hedging and token burn without improving
  judgment; objective validity belongs to each track's own independent
  `research-reviewer`.
- **No duplicate raw verification:** do not re-read or re-verify a delegated
  track's raw files, receipts, or hashes in the coordinator session (each
  track's own lead and `research-reviewer` own that check); inspect raw
  artifacts only to resolve an escalated contradiction or before promoting a
  headline win.
- **Interrupt only on invalidation:** message a running lead only when a new
  human decision, cross-track discovery, or upstream break changes what it must
  do — or once to unblock a lead that stalled waiting on sign-off, reaffirming
  its upfront authority. Every message wakes its full context.

## 4. Synthesize Between Waves and Rotate

- **Scheduled cross-pollination:** once a wave finishes (or at a planned
  checkpoint), pull the tracks' written reports alongside any targeted
  literature scouting, then make settled portfolio calls (combine, invert an
  assumption, or retire refuted lines; escalate open direction calls and wins
  ready to promote to the user).
- **Capture and clean up:** once per wave, spawn `sweeper` (passing session and
  work refs) for settled findings and retired directions worth keeping in the
  KB — skipping trivial or abandoned dead ends — update the agenda and
  dashboard, and retire finished tracks (closing only track sessions you
  launched).
- **Rotate the coordinator session:** hand off the coordinator fresh via
  `/handoff` after a wave or two (or once compactions start stacking) so
  accumulated messages and history do not bloat context across waves.
