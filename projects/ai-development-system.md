# AI-Assisted Development System: how I build software

**Status:** The AI Development Partnership workflow is in use on my current projects. The earlier AI Development Orchestrator is a suspended research prototype; its final benchmark failed and the result is documented below.  
**Case study:** [operanteng.com/work/ai-orchestrator](https://operanteng.com/work/ai-orchestrator)

## Problem

AI coding tools can write a feature in minutes, but the model that wrote the code is a poor judge of it, and its tests can pass for the wrong reasons. Letting an agent loop without limits puts the codebase, the machine and the budget at risk.

## Current workflow: AI Development Partnership

A short PowerShell coordination script, using the native CLIs only, with no custom server or database:

```mermaid
flowchart LR
  S[Spec with acceptance criteria] --> A[My approval]
  A --> C[Claude Code implements]
  C --> T[Script runs the approved tests]
  T --> X[Codex reviews the real diff]
  X -->|blocking findings,<br/>capped rounds| C
  X --> V[Review checked against<br/>criteria and test results]
  V --> H[I accept or reject]
```

- The specification and my authorization are kept outside the target repository, and the run stops if either changes.
- Every run keeps its prompts, commands, agent output, test output and reviews as evidence.
- Used for checkpoints of Termite Inspection Software, InspectOS and the Contractor Acquisition Scanner.

## Earlier research: AI Development Orchestrator

A Python orchestrator (standard library core) that ran each change as a persisted state machine: read-only planning, implementation by Claude Code inside a container, static validation, independent review by an OpenAI model, a capped correction loop, and three separate human approvals in a local dashboard.

- Generated tests ran only in a hardened Podman container with no network, a read-only filesystem and no host mounts, after the sandbox configuration was verified live.
- Approvals were bound to a hash of the task, configuration and orchestrator code.
- Spending caps per session, per reviewer call and day, and per checkpoint.

**Outcome:** 17 recorded live runs produced one accepted increment on a small test tool. The final benchmark in December 2026 failed: the implementer hit its spending cap and the checkpoint produced no usable code. Limits tuned on small runs did not hold for larger work, so I suspended it and moved to the simpler partnership workflow above.

## Technology

PowerShell, Claude Code CLI, OpenAI Codex CLI, Python 3.14, SQLite, FastAPI, Jinja2, HTMX, OpenAI Responses API, Podman, seccomp, pytest.

## Screenshot

![Independent review findings](https://operanteng.com/portfolio/ai-orchestrator/review-findings.webp)

## My role

Designed both systems, their security and approval gates, and the evaluation that ended the orchestrator. I use the partnership workflow as my day-to-day delivery process.
