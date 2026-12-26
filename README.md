# meridian-ml-workflow

An AI/ML research workflow layered on [meridian-dev-workflow](https://github.com/haowjy/meridian-dev-workflow).
It includes that package's engineering team (`coder`, `routine-coder`, `reviewer`,
`prober`, `investigator`, `/dev-workflow`, `/rethink-structure`) and adds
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
| `research-lead` | primary | Leads an AI/ML research track from hypothesis and controls through independent audits, KB capture, and shipped PRs. Multiple tracks run in parallel as separate sessions. |
| `research-tech` | subagent | ML research engineer (the `coder` equivalent for experiments): builds fail-closed harnesses, datasets, and training/eval code, and runs released replications, ablations, or bounded exploratory sweeps. |
| `research-reviewer` | subagent | Read-only adversarial scientific auditor for pre-run design/data gates and post-run win/kill audits (`sandbox: read-only` is enforced natively on Codex/Claude; prefer an enforcing route like `astra`/`opus` or read-only copies when auditing live directories). |

## Skills

| Skill | What it makes the agent do |
|---|---|
| `research-workflow` | Run an AI/ML track with pre-run and post-run independent audits, spend and proxy limits, a compact findings ledger alongside raw run receipts, external checks on verified surprises, and `/dev-workflow` PR shipping. |
| `experiment-design` | Specify matched controls, ceilings, per-outcome claim limits, frozen content-hash manifests, fail-closed input checks, machine-generated receipts linking raw inputs to outputs, non-confirmation preflights, and domain checks (levers, data/splits, LLM/RL, image/multimodal). |
| `experiment-audit` | Run a read-only pre-run or post-run audit of receipts, frozen manifests, raw inputs, full outputs (across winners, losers, and ruled-out arms), and recomputed metrics, ending in one of four verdicts (`valid`, `valid with caveats`, `needs evidence`, `confounded`). |
| `experiment-loop` | Execute a bounded exploratory search inside a frozen manifest: one variable per attempt, causal failure logs, unbiased rescoring when a metric is revised, and escalation on plateaus. |
