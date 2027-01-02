# meridian-ml-workflow

An AI/ML research workflow layered on [meridian-dev-workflow](https://github.com/haowjy/meridian-dev-workflow).
It includes that package's engineering team (`coder`, `routine-coder`, `reviewer`,
`prober`, `investigator`, `/dev-workflow`, `/structure-rethink`) and adds
experimental-validity checks for LLM, RL, vision, diffusion, and multimodal
research.

## Install

```bash
meridian mars add haowjy/meridian-ml-workflow
```

`meridian-dev-workflow` (and `meridian-base`) install alongside it automatically.

## Agents

| Agent | Mode | Role |
|---|---|---|
| `principal-investigator` | primary | Home research director across multiple AI/ML tracks: sets the research agenda, scouts outside literature, allocates shared compute and quota, hands off autonomous `research-lead` waves, and synthesizes cross-track findings without building code or running experiments. |
| `research-lead` | primary | Leads an AI/ML research track from hypothesis and controls through canaries, independent audits, milestone `sweeper` capture, and shipped PRs. Multiple tracks run in parallel as separate sessions. |
| `research-tech` | subagent | ML research engineer (the `coder` equivalent for experiments): builds fail-closed harnesses, datasets, and training/eval code, and runs released replications, ablations, or exploratory sweeps. |
| `research-reviewer` | subagent | Read-only adversarial scientific auditor for paid/bulk-canary/`CONFIRMATORY` pre-run gates and post-run win/kill audits (`sandbox: read-only` is enforced natively on Codex/Claude; use an enforcing route within project/user model policy or read-only copies when auditing live directories). |

## Skills

| Skill | What it makes the agent do |
|---|---|
| `principal-investigator` | Run as the home research director across tracks: triage literature vs. empirical questions, manage the agenda and shared resources, hand off autonomous `research-lead` waves, synthesize findings, and capture milestones. |
| `research-lead` | Lead a single AI/ML research track inline or via the `research-lead` agent: delegate builds/execution, run stage-matched independent audits, own scientific calls, and ship verified findings and code. |
| `research-waves` | Working method for coordinating autonomous parallel research tracks in bounded waves: mission-command handoffs without mid-track permission loops, deterministic shared-resource locks, short exception-only handbacks, and between-wave synthesis with periodic coordinator rotation. |
| `research-workflow` | Run an AI/ML track with canary-before-scale discipline, stage-matched pre-run (capped at 2 rounds) and post-run independent audits, bounded exploratory iteration, milestone `sweeper` capture, external checks on verified surprises, and `/dev-workflow` PR shipping. |
| `experiment-design` | Specify matched controls, ceilings, claim limits, clean-git + split-hash provenance, fail-closed input checks, compact `receipt.json` links from raw inputs to outputs, realistic preflights, and domain checks (data/splits, LLM/RL/blind checks, image/multimodal). |
| `experiment-audit` | Run a read-only pre-run or post-run audit of reachable scientific confounds—receipts, raw inputs, full outputs (across winners, losers, and ruled-out arms), and recomputed metrics—ending in `ready` or `fix first` before a run, or `valid`, `valid with caveats`, `needs evidence` or `confounded` after one. |
