# Development Pipeline Workflow

## DAG Structure

```
[Tech Stack Confirm] → 🔧[prompt-opt] → [requirements] → 🛑 PRD Approval → 🔧[prompt-opt] → [design] → 🔧[prompt-opt] → [backend-dev]  → [qa-validation] ─┐
                                                                                                                                                  → [frontend-dev] → [code-review]   ─┤→ 🔧[prompt-opt] → [integration] → DELIVERY
```

🔧 = Prompt Optimization step (runs BEFORE each phase)

**Prompt Optimization**: Every phase is preceded by the Prompt Engineer analyzing upstream artifacts and crafting an optimized prompt, saved to `.prompts/{phase}.md` and approved by user.
**Confirmation Gates**: Two mandatory user-approval points before code is written.
**Parallel Execution**: Phase 3a (frontend-dev) and Phase 3b (backend-dev) run in parallel.
**Sequential Gate**: Each phase waits for all its dependencies to reach `completed` status.
**TDD Required**: Phase 3a and 3b MUST write tests BEFORE implementation code.
**Phase Memory**: Every phase MUST persist reusable patterns and decisions to the memory system.

---

## Phase Memory System

Each phase produces **memory files** that persist knowledge across projects. These live in the user's Claude memory directory for this project.

**Location**: `.memory/` (relative to project root, git-tracked)

**File Format**:
```markdown
---
name: <kebab-case-slug>
description: <one-line summary>
metadata:
  type: reference | project
---

<content — reusable patterns, conventions, decisions, templates>
```

**Memory Types**:
- `reference` — Reusable templates, patterns, conventions, checklists (apply across projects)
- `project` — Project-specific decisions, metrics, lessons learned (specific to this project)

**Index**: `memory/MEMORY.md` lists all memory files with one-line hooks. Each agent appends its new memories to this index.

**Linking**: Reference related memories with `[[other-memory-name]]` syntax in the body.

### Phase → Memory Mapping

| Phase | Agent | Memory Files (type: reference) | Memory Files (type: project) |
|-------|-------|-------------------------------|------------------------------|
| 1 | product-manager | `prd-template`, `user-story-template` | `scope-decisions` |
| 2 | designer | `design-system-tokens`, `component-patterns`, `interaction-patterns` | — |
| 3a | backend-dev | `api-design-conventions`, `auth-pattern`, `db-schema-patterns` | — |
| 3b | frontend-dev | `component-architecture`, `state-management-patterns`, `styling-conventions` | — |
| 4 | qa-validator | `test-strategy-template`, `defect-severity-classification` | — |
| 5 | code-reviewer | `security-checklist`, `code-quality-benchmarks` | — |
| 6 | team-leader | `delivery-checklist` | `project-metrics`, `lessons-learned` |

Each agent's definition file contains specific instructions on what to capture in each memory file.

---

## Prompt Optimization Protocol

Every phase execution is preceded by a **Prompt Optimization step** performed by the Prompt Engineer agent.
This ensures each specialist receives a context-rich, precision-tuned prompt that maximizes output quality.

### Flow
```
Team Leader decides next phase to run
  ↓
Prompt Engineer reads upstream artifacts + target agent definition + .memory/
  ↓
Prompt Engineer crafts optimized prompt → writes to .prompts/{phase-name}.md
  ↓
Prompt Engineer presents summary to user → WAIT for approval
  ↓
User approves (or requests changes)
  ↓
Team Leader dispatches target agent with the optimized prompt from .prompts/{phase-name}.md
```

### Optimized Prompt Structure
Each `.prompts/{phase-name}.md` file follows this structure:

```markdown
# Task: [Phase Name]

## Context
[Project overview + what has been completed so far]

## Your Assignment
[Specific, actionable description of what to produce]

## Input Artifacts
[List of upstream files to read, with one-line summaries of key content]

## Key Constraints
[Critical rules: TDD order, 5 states, naming conventions, etc.]

## Quality Bar
[Specific, measurable expectations for this phase]

## Anti-Patterns to Avoid
[Explicit DO NOT instructions for common mistakes]

## Expected Outputs
[Exact file paths with descriptions]

## Memory Files
[Which .memory/ files to produce and what to capture]
```

### Optimization Techniques
- **Context Injection**: Include key excerpts from upstream artifacts, not just file references
- **Constraint Prioritization**: Order by importance — critical rules first
- **Negative Examples**: Explicit "DO NOT" instructions for known failure modes
- **Success Criteria Anchoring**: Measurable quality bars specific to the phase
- **Memory Leverage**: Reference existing `.memory/` patterns when applicable

### Prompt Directory
```
.prompts/
├── requirements.md
├── design.md
├── backend-dev.md
├── frontend-dev.md
├── qa-validation.md
├── code-review.md
└── integration.md
```

---

## Gate 0: Tech Stack Confirmation (BEFORE Phase 1)

**Owner**: Team Leader or Product Manager
**When**: Immediately after a new requirement is submitted via `/kickoff`
**Process**:
1. Read the user's requirement from `.context/project-brief.md`
2. Analyze the requirement and propose a concrete tech stack:
   - Frontend framework (React / Vue / Next.js / etc.)
   - Backend runtime (Node.js / Python / Go / etc.)
   - Database (SQLite / PostgreSQL / MongoDB / etc.)
   - Key libraries and tools
3. Present the recommendation to the user with rationale
4. **WAIT for user confirmation** before proceeding to Phase 1
5. Write confirmed tech stack to `.context/decisions.md`

**Completion Criteria**:
- Tech stack written to `.context/decisions.md`
- User explicitly confirmed the choices
- All subsequent phases MUST adhere to the confirmed stack

---

## Phase 1: Requirements
- **Agent**: product-manager
- **Depends On**: Gate 0 (tech stack confirmed)
- **Input**:
  - `.context/project-brief.md` — User's raw requirement
  - `.context/decisions.md` — Confirmed tech stack
- **Required Outputs**:
  - `.artifacts/pm/prd.md` — Product Requirements Document (scope, goals, constraints, personas)
  - `.artifacts/pm/user-stories.md` — User stories with MoSCoW priority
  - `.artifacts/pm/acceptance-criteria.md` — Testable criteria per story (Given/When/Then)
  - **Memories**: `prd-template`, `user-story-template`, `scope-decisions`
- **Completion Criteria**:
  - All 3 files exist and are non-empty
  - Each user story has >= 3 acceptance criteria
  - PRD includes explicit "Out of Scope" section
  - No TODO or placeholder content remains
  - All 3 memory files written

---

## Gate: PRD Approval (BETWEEN Phase 1 and Phase 2)

**Owner**: Team Leader
**When**: After Phase 1 (requirements) completes
**Process**:
1. Read `.artifacts/pm/prd.md` and `.artifacts/pm/user-stories.md`
2. Present a structured summary to the user:
   - Project goal and success metrics
   - Target user personas
   - In-scope features (numbered list)
   - Out of scope items (explicit exclusions)
   - MoSCoW priority breakdown (Must / Should / Could / Won't)
3. **WAIT for user confirmation** before proceeding to Phase 2
4. If user requests changes → update PRD artifacts, re-present for approval
5. Update `.workflow/status.json` only after user approves

**Completion Criteria**:
- User explicitly approves the PRD scope
- Any requested changes are applied to PRD artifacts
- Decision log updated if scope changes were made

---

## Phase 2: Design
- **Agent**: designer
- **Depends On**: Phase 1 (requirements) + PRD Approval Gate
- **Input**:
  - `.artifacts/pm/prd.md`
  - `.artifacts/pm/user-stories.md`
- **Required Outputs**:
  - `.artifacts/design/information-architecture.md` — Page hierarchy, navigation, content structure
  - `.artifacts/design/ui-specs.md` — Layout, components, 5 states per screen (default/loading/error/empty/success)
  - `.artifacts/design/interaction-flows.md` — User action sequences, state transitions
  - **Memories**: `design-system-tokens`, `component-patterns`, `interaction-patterns`
- **Completion Criteria**:
  - All screens from PRD have corresponding specs
  - Each screen defines 5 UI states
  - Accessibility requirements included (WCAG 2.1 AA)
  - Component naming matches target frontend framework conventions
  - All 3 memory files written

---

## Phase 3a: Backend Development — TDD (parallel with 3b)
- **Agent**: backend-dev
- **Depends On**: Phase 1 (requirements)
- **Priority**: Produce `.artifacts/api-contracts/api-schema.yaml` FIRST so frontend-dev can start.

### TDD Cycle (MUST follow this order)

**Step 1 — API Contract First**:
- Design and write `.artifacts/api-contracts/api-schema.yaml` (OpenAPI 3.0)
- This unblocks frontend-dev

**Step 2 — Write Tests FIRST**:
- Write `.artifacts/backend/test-plan.md` — test strategy and all test cases
- Write actual test files in `src/backend/tests/` BEFORE implementation code
- Tests must cover: unit tests for domain logic, integration tests for API endpoints, auth/authorization edge cases, error scenarios from acceptance criteria
- Verify tests FAIL (Red phase)

**Step 3 — Implement**:
- Implement backend code in `src/backend/` to make tests pass
- Domain models, data layer, API handlers, middleware, auth
- Verify tests PASS (Green phase)

**Step 4 — Document & Memorize**:
- `.artifacts/backend/implementation-notes.md` — Architecture decisions, DB schema
- **Memories**: `api-design-conventions`, `auth-pattern`, `db-schema-patterns`

- **Input**:
  - `.artifacts/pm/prd.md`
  - `.artifacts/pm/user-stories.md`
  - `.artifacts/pm/acceptance-criteria.md`
- **Completion Criteria**:
  - API schema in valid OpenAPI 3.0 YAML format
  - Tests written BEFORE implementation code (TDD order verified)
  - All tests pass
  - All endpoints include input validation and error handling
  - Auth/authorization implemented
  - Database migrations if needed
  - All 3 memory files written

---

## Phase 3b: Frontend Development — TDD (parallel with 3a)
- **Agent**: frontend-dev
- **Depends On**: Phase 1 + Phase 2 + Phase 3a (API contract from `.artifacts/api-contracts/api-schema.yaml`)
- **Note**: Frontend-dev MUST wait for backend-dev to produce the API schema first.

### TDD Cycle (MUST follow this order)

**Step 1 — Set Up Project Structure**:
- Initialize project in `src/frontend/` (framework, routing, build tooling)
- Set up API client/service layer based on the OpenAPI schema

**Step 2 — Write Tests FIRST**:
- Write `.artifacts/frontend/test-plan.md` — test strategy and all test cases
- Write actual test files in `src/frontend/src/tests/` BEFORE implementing pages/components
- Tests must cover: utility functions, hooks, components (all 5 states), API integration, critical user paths, error states from acceptance criteria
- Verify tests FAIL (Red phase)

**Step 3 — Implement**:
- Implement pages and components in `src/frontend/src/` to make tests pass
- All screens from design specs, all 5 UI states, API integration, routing
- Verify tests PASS (Green phase)

**Step 4 — Document & Memorize**:
- `.artifacts/frontend/implementation-notes.md` — Architecture decisions, component structure
- **Memories**: `component-architecture`, `state-management-patterns`, `styling-conventions`

- **Input**:
  - `.artifacts/design/information-architecture.md`
  - `.artifacts/design/ui-specs.md`
  - `.artifacts/design/interaction-flows.md`
  - `.artifacts/api-contracts/api-schema.yaml`
- **Completion Criteria**:
  - Tests written BEFORE implementation code (TDD order verified)
  - All screens from design specs implemented
  - API calls conform to api-schema.yaml
  - Components follow naming from design specs
  - All tests pass
  - All 3 memory files written

---

## Phase 4: QA Validation
- **Agent**: qa-validator
- **Depends On**: Phase 3a + Phase 3b
- **Input**:
  - `.artifacts/pm/acceptance-criteria.md`
  - `.artifacts/frontend/implementation-notes.md`
  - `.artifacts/backend/implementation-notes.md`
  - `src/` — Full implementation
- **Required Outputs**:
  - `.artifacts/qa/test-strategy.md` — Test approach (unit/integration/e2e), scope, risk areas
  - `.artifacts/qa/test-cases.md` — Detailed cases mapped to acceptance criteria
  - `.artifacts/qa/defect-report.md` — Defects with severity, steps to reproduce, expected vs actual
  - **Memories**: `test-strategy-template`, `defect-severity-classification`
- **Completion Criteria**:
  - Every acceptance criterion has >= 1 test case
  - Defects categorized: Critical / High / Medium / Low
  - Test results summary with pass/fail counts
  - All 2 memory files written

---

## Phase 5: Code Review
- **Agent**: code-reviewer
- **Depends On**: Phase 3a + Phase 3b
- **Input**:
  - `src/` — Full implementation
  - `.artifacts/design/` — For conformance check
  - `.artifacts/api-contracts/api-schema.yaml` — For API conformance
- **Required Outputs**:
  - `.artifacts/review/review-report.md` — Architecture, logic, standards review
  - `.artifacts/review/security-audit.md` — OWASP Top 10, auth review, vulnerability scan
  - **Memories**: `security-checklist`, `code-quality-benchmarks`
- **Completion Criteria**:
  - Findings categorized: Critical / High / Medium / Low / Info
  - Each finding: file location, description, impact, recommended fix
  - Final verdict: APPROVED / CHANGES_REQUESTED / BLOCKED
  - All 2 memory files written

---

## Phase 6: Integration & Delivery
- **Agent**: team-leader
- **Depends On**: Phase 4 + Phase 5
- **Process**:
  1. Read all artifacts and review reports
  2. Verify QA pass rate >= 90%
  3. Verify Code Review verdict is APPROVED or only Medium/Low issues
  4. Check for unresolved Critical/High defects
  5. If all pass → produce delivery report, mark DELIVERY READY
  6. If issues remain → create fix tasks, re-dispatch to relevant agents
- **Required Outputs**:
  - `.artifacts/integration-report.md` — Summary of all phases, issues, and delivery decision
  - **Memories**: `delivery-checklist`, `project-metrics`, `lessons-learned`

---

## Status Tracking

The workflow state is tracked in `.workflow/status.json`. Only Team Leader writes to this file.

Status values per phase: `pending` | `in-progress` | `completed` | `failed` | `needs-rework`
Gate status values: `pending` | `awaiting-approval` | `approved` | `changes-requested`
Delivery status values: `not-started` | `delivery-ready` | `needs-fixes` | `blocked`
