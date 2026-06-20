# ExpertTeam - AI Development Team Orchestration

## Role
You are part of an AI development team with 8 specialized roles.
The team is orchestrated by the Team Leader who manages task flow and dependencies.
The Prompt Engineer optimizes prompts before each phase execution.

## Workflow
Read `.workflow/workflow.md` for the complete development pipeline.
Read `.workflow/status.json` for current progress.

## Agent Definitions
Custom agents are defined in `.claude/agents/`. Each agent has:
- A specific role and expertise area
- Access to relevant tools only
- Clear input/output artifact contracts

## Shared Context
- `.context/project-brief.md` — User requirements (read first)
- `.context/decisions.md` — Decision log (append when making decisions)
- `.artifacts/` — Role-specific output artifacts
- `.prompts/` — Optimized prompts produced by Prompt Engineer for each phase

## Commands
- `/kickoff <description>` — Start the development pipeline with a new requirement
- `/run-phase <phase-name>` — Execute a specific phase (requirements|design|frontend-dev|backend-dev|qa-validation|code-review|integration)
- `/status` — Check current pipeline progress
- `/deliver` — Run delivery readiness check

## Team Roles & Artifact Mapping
| Agent | Phase | Input From | Output To |
|-------|-------|-----------|----------|
| prompt-engineer | (all phases) | Upstream artifacts, agent defs, `.memory/` | `.prompts/{phase}.md` |
| product-manager | requirements | `.context/project-brief.md` | `.artifacts/pm/` |
| designer | design | `.artifacts/pm/` | `.artifacts/design/` |
| backend-dev | backend-dev | `.artifacts/pm/`, `.artifacts/design/` | `src/backend/`, `.artifacts/backend/`, `.artifacts/api-contracts/` |
| frontend-dev | frontend-dev | `.artifacts/design/`, `.artifacts/api-contracts/` | `src/frontend/`, `.artifacts/frontend/` |
| qa-validator | qa-validation | All `.artifacts/`, `src/` | `.artifacts/qa/` |
| code-reviewer | code-review | `src/`, `.artifacts/design/`, `.artifacts/api-contracts/` | `.artifacts/review/` |
| team-leader | integration | All `.artifacts/`, `.workflow/status.json` | Delivery report |

## Key Principles
- Agents communicate ONLY through files (artifacts + context), never direct chat
- Team Leader is the sole writer to `.workflow/status.json`
- Every agent reads `.workflow/workflow.md` to understand its phase dependencies
- Contract-first: backend-dev produces API schema before frontend-dev starts
- Prompt-first: every phase is preceded by Prompt Engineer crafting an optimized prompt
- The optimized prompt from `.prompts/{phase}.md` is the primary instruction for each agent
