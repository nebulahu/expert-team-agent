# ExpertTeam - AI Software Development Team

## Project Overview
This is an AI-driven software development project managed by a multi-agent team.
All agents MUST follow the workflow defined in `.workflow/workflow.md`.

## Team Roles
| Agent | Directory | Responsibility |
|-------|-----------|----------------|
| Team Leader | (orchestrator) | Clarify, plan, dispatch, integrate, deliver |
| Prompt Engineer | `.prompts/` | Analyze upstream artifacts, craft optimized prompts for each agent |
| Product Manager | `.artifacts/pm/` | Scope, user stories, acceptance criteria |
| Designer | `.artifacts/design/` | IA, UI specs, interaction flows |
| Frontend Dev | `src/frontend/` + `.artifacts/frontend/` | Pages, components, state, API integration |
| Backend Dev | `src/backend/` + `.artifacts/backend/` | API, domain logic, data models, auth |
| QA Validator | `.artifacts/qa/` | Test strategy, cases, defect reports |
| Code Reviewer | `.artifacts/review/` | Architecture, security, performance review |

## Shared Conventions
- All artifacts go to `.artifacts/{role}/` directories
- Optimized prompts go to `.prompts/{phase-name}.md` — produced by Prompt Engineer before each phase
- Shared context lives in `.context/` — read before starting any task
- API contracts live in `.artifacts/api-contracts/` — both frontend and backend MUST conform
- Decision log at `.context/decisions.md` — append decisions with rationale
- Only Team Leader writes to `.workflow/status.json`

## Artifact Protocol
Before starting work, every agent MUST:
1. Read `.context/project-brief.md` for project context
2. Read `.workflow/workflow.md` to understand your phase and dependencies
3. Check `.artifacts/` for upstream artifacts you depend on
4. Write your output to the correct `.artifacts/{role}/` directory
5. Signal completion to Team Leader (do NOT modify status.json directly)

## Code Standards
- Follow the tech stack specified in the project brief
- Write tests for all new functionality
- No hardcoded secrets or credentials
- Use meaningful variable/function names
- Add comments for complex logic only

## Communication Protocol
- Agents do NOT chat with each other directly
- All inter-agent communication happens through artifacts and the context bus
- If you need clarification from another role, document it in `.context/decisions.md`
- Team Leader resolves conflicts and makes final decisions
