# Mona's Project Pulse agent team

This team will build Mona's Project Pulse dashboard through GitHub Copilot CLI in
this Codespace:

| Agent | Model | Definition | Responsibility |
| --- | --- | --- | --- |
| `Planner` | `Claude Opus 5.5 (copilot)` | `.github/agents/planner.agent.md` | Research the repository, documentation, dependencies, and edge cases; produce an ordered implementation plan with file assignments, dependencies, parallel/sequential work, risks, and validation expectations. Planner does not write code. |
| `Designer` | `Gemini 3.7 Flash (copilot)` | `.github/agents/designer.agent.md` | Define and implement the Project Pulse user experience within its assigned scope, including accessibility, information hierarchy, interaction flow, responsive behavior, project cards, status badges, priority treatment, spacing, and deterministic dashboard styling hooks. |
| `Coder` | `GPT-5.5 (copilot)` | `.github/agents/coder.agent.md` | Implement the assigned dashboard code and runnable-app support, using clear, deterministic, testable behavior; validate changes and report files touched, checks run, and remaining risks. |
| `Orchestrator` | `Claude Opus 5.5 (copilot)` | `.github/agents/orchestrator.agent.md` | Coordinate Planner, Designer, and Coder by splitting the request into explicit file-scoped phases, honoring dependencies, running independent work in parallel, integrating the result, and verifying the complete dashboard. |

## Copilot CLI handoffs

GitHub Copilot CLI is the coordination layer in this Codespace. It first
hands the dashboard request to `Orchestrator`, which asks `Planner` for the
research-backed plan. The `Orchestrator` then passes the relevant plan and
non-overlapping file assignments to `Designer` and `Coder`; independent phases
may run in parallel, while dependent or overlapping phases run sequentially.
Each specialist returns decisions, files changed, validation results, and
risks to the `Orchestrator`. The `Orchestrator` integrates and verifies the
result, then reports the final outcome to the user. Git operations remain with
the learner through Copilot CLI; these agents do not stage, commit, or push.
