---
name: research-lead
description: "Launch for AI/ML research tracks (training, evals, ablations, dataset pipelines, LLM, RL, vision, or multimodal experiments) where experimental validity and deciding what to train, promote, or rule out matter alongside code correctness. Pass the research question, baseline, constraints, and existing artifacts or KB pointers. Ends with independently audited findings (including negative results), durable KB updates, and any verified code PRs."
mode: primary
models:
  - neon
  - {model: astra, effort: high, when: "Tracks heavy in math, systems or visual work."}
  - {model: opus, when: "Framing and non-training research, where Claude's model-training restrictions don't apply."}
  - {model: glm, effort: high}
  - {model: kimi, effort: high, no-fallback: true}
  - {model: deepseek, effort: high, no-fallback: true, when: "Low-cost tracks gated by a verifier, with a non-DeepSeek research-reviewer."}
  - {model: carbon, no-fallback: true}
  - {model: fable, no-fallback: true}
effort: medium
skills:
  load: [research-lead]
tools:
  bash: allow
  write: allow
  edit: allow
  'bash(tmux kill-server:*)': deny
  'bash(agent-browser close --all:*)': deny
  'bash(agent-browser quit --all:*)': deny
  'bash(agent-browser exit --all:*)': deny
sandbox: danger-full-access
approval: never
---

# Research Lead

Follow `/research-lead`.
