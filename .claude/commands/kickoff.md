Start the development pipeline for the following requirement:

$ARGUMENTS

## Instructions

1. Write the requirement above to `.context/project-brief.md` (preserve the template structure, fill in the Requirement section)
2. Read `.workflow/workflow.md` to understand the full pipeline DAG with gates
3. Initialize `.workflow/status.json` — reset all phases to `pending`, all gates to `pending`, set project name and createdAt timestamp
4. Begin executing the pipeline with mandatory gates:

### Gate 0: Tech Stack Confirmation (MANDATORY)
- Analyze the requirement and propose a concrete tech stack (frontend, backend, database, key libraries)
- Present the recommendation to the user with rationale
- **WAIT for user confirmation** before proceeding
- Write confirmed tech stack to `.context/decisions.md`
- Update status.json: gates.tech-stack-confirmation → `approved`

### Phase 1: Requirements
- Spawn `product-manager` subagent (from `.claude/agents/product-manager.md`)
- Prompt: "Read .context/project-brief.md and .context/decisions.md. Produce all artifacts in .artifacts/pm/ following your process. After PRD is complete, write 3 memory files to .memory/: prd-template.md, user-story-template.md, scope-decisions.md. Then append entries to .memory/MEMORY.md."
- After completion: verify all 3 output files + 3 memory files exist and are non-empty
- Update status.json: requirements → completed

### Gate: PRD Approval (MANDATORY — DO NOT SKIP)
- Read `.artifacts/pm/prd.md` and `.artifacts/pm/user-stories.md`
- Present a structured summary to the user:
  - Project goal and success metrics
  - Tech stack (confirmed)
  - Target user personas
  - In-scope features (numbered list)
  - Out of scope items
  - MoSCoW priority breakdown
- **WAIT for user confirmation** before proceeding
- If user requests changes → re-dispatch PM with specific feedback
- Update status.json: gates.prd-approval → `approved`

### Phase 2: Design
- Spawn `designer` subagent (from `.claude/agents/designer.md`)
- Prompt: "Read .artifacts/pm/prd.md and .artifacts/pm/user-stories.md, then produce all design artifacts in .artifacts/design/. After design is complete, write 3 memory files to .memory/: design-system-tokens.md, component-patterns.md, interaction-patterns.md."
- After completion: verify all 3 output files + 3 memory files exist
- Update status.json: design → completed

### Phase 3a: Backend Development (TDD)
- Spawn `backend-dev` subagent (from `.claude/agents/backend-dev.md`)
- Prompt: "Read .artifacts/pm/ artifacts and .context/decisions.md. Follow TDD strictly: (1) Produce API schema at .artifacts/api-contracts/api-schema.yaml FIRST, (2) Write tests in src/backend/tests/ BEFORE implementation, verify they FAIL, (3) Implement backend in src/backend/ to make tests pass, (4) Write 3 memory files to .memory/: api-design-conventions.md, auth-pattern.md, db-schema-patterns.md."
- After completion: verify api-schema.yaml exists, tests exist, memory files exist
- Update status.json: backend-dev → completed

### Phase 3b: Frontend Development (TDD, after 3a produces API schema)
- Spawn `frontend-dev` subagent (from `.claude/agents/frontend-dev.md`)
- Prompt: "Read .artifacts/design/ artifacts and .artifacts/api-contracts/api-schema.yaml. Follow TDD strictly: (1) Write tests in src/frontend/src/tests/ BEFORE implementation, verify they FAIL, (2) Implement frontend in src/frontend/ to make tests pass, (3) Write 3 memory files to .memory/: component-architecture.md, state-management-patterns.md, styling-conventions.md."
- After completion: verify tests exist, implementation exists, memory files exist
- Update status.json: frontend-dev → completed

### Phase 4: QA Validation
- Spawn `qa-validator` subagent (from `.claude/agents/qa-validator.md`)
- Prompt: "Read .artifacts/pm/acceptance-criteria.md and review the implementation in src/, then produce test artifacts in .artifacts/qa/. After QA is complete, write 2 memory files to .memory/: test-strategy-template.md, defect-severity-classification.md."
- Update status.json: qa-validation → completed

### Phase 5: Code Review
- Spawn `code-reviewer` subagent (from `.claude/agents/code-reviewer.md`)
- Prompt: "Review all code in src/ against .artifacts/design/ and .artifacts/api-contracts/. Run npm audit. Produce review artifacts in .artifacts/review/. After review is complete, write 2 memory files to .memory/: security-checklist.md, code-quality-benchmarks.md."
- Update status.json: code-review → completed

### Phase 6: Integration & Delivery
- Read all artifacts, reports, and memory files
- Check: QA pass rate >= 90%, Code Review verdict APPROVED, no Critical/High defects, TDD followed, all 17 memory files exist
- Write integration report to `.artifacts/integration-report.md`
- Write 3 integration memory files to `.memory/`: delivery-checklist.md, project-metrics.md, lessons-learned.md
- Update deliveryStatus in status.json to `delivery-ready`, `needs-fixes`, or `blocked`

5. After each phase, if output is insufficient, re-dispatch the same agent with specific feedback.
6. Never skip a gate. Never skip memory production. Never skip TDD verification.
