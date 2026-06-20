Start the development pipeline for the following requirement:

$ARGUMENTS

## Instructions

1. Write the requirement above to `.context/project-brief.md` (preserve the template structure, fill in the Requirement section)
2. Read `.workflow/workflow.md` to understand the full pipeline DAG with gates and prompt optimization
3. Initialize `.workflow/status.json` — reset all phases to `pending`, all gates to `pending`, set project name and createdAt timestamp
4. Begin executing the pipeline with mandatory gates:

### Gate 0: Tech Stack Confirmation (MANDATORY)
- Analyze the requirement and propose a concrete tech stack (frontend, backend, database, key libraries)
- Present the recommendation to the user with rationale
- **WAIT for user confirmation** before proceeding
- Write confirmed tech stack to `.context/decisions.md`
- Update status.json: gates.tech-stack-confirmation → `approved`

### 🔧 Prompt Optimization (before each phase)
Before dispatching any specialist agent, you MUST:
1. Spawn `prompt-engineer` (from `.claude/agents/prompt-engineer.md`)
2. Prompt Engineer reads upstream artifacts + target agent definition + `.memory/` files
3. Prompt Engineer writes optimized prompt to `.prompts/{phase-name}.md`
4. Prompt Engineer presents optimization summary → **WAIT for user approval**
5. Only after approval → proceed to dispatch the target agent

### Phase 1: Requirements
- **PROMPT OPT**: Dispatch prompt-engineer for `product-manager` → produces `.prompts/requirements.md` → user approves
- Spawn `product-manager` subagent with the optimized prompt from `.prompts/requirements.md`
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
- **PROMPT OPT**: Dispatch prompt-engineer for `designer` → produces `.prompts/design.md` → user approves
- Spawn `designer` subagent with the optimized prompt from `.prompts/design.md`
- After completion: verify all 3 output files + 3 memory files exist
- Update status.json: design → completed

### Phase 3a: Backend Development (TDD)
- **PROMPT OPT**: Dispatch prompt-engineer for `backend-dev` → produces `.prompts/backend-dev.md` → user approves
- Spawn `backend-dev` subagent with the optimized prompt from `.prompts/backend-dev.md`
- After completion: verify api-schema.yaml exists, tests exist, memory files exist
- Update status.json: backend-dev → completed

### Phase 3b: Frontend Development (TDD, after 3a produces API schema)
- **PROMPT OPT**: Dispatch prompt-engineer for `frontend-dev` → produces `.prompts/frontend-dev.md` → user approves
- Spawn `frontend-dev` subagent with the optimized prompt from `.prompts/frontend-dev.md`
- After completion: verify tests exist, implementation exists, memory files exist
- Update status.json: frontend-dev → completed

### Phase 4: QA Validation
- **PROMPT OPT**: Dispatch prompt-engineer for `qa-validator` → produces `.prompts/qa-validation.md` → user approves
- Spawn `qa-validator` subagent with the optimized prompt from `.prompts/qa-validation.md`
- Update status.json: qa-validation → completed

### Phase 5: Code Review
- **PROMPT OPT**: Dispatch prompt-engineer for `code-reviewer` → produces `.prompts/code-review.md` → user approves
- Spawn `code-reviewer` subagent with the optimized prompt from `.prompts/code-review.md`
- Update status.json: code-review → completed

### Phase 6: Integration & Delivery
- **PROMPT OPT**: Dispatch prompt-engineer for integration → produces `.prompts/integration.md` → user approves
- Read all artifacts, reports, and memory files
- Check: QA pass rate >= 90%, Code Review verdict APPROVED, no Critical/High defects, TDD followed, all 17 memory files exist
- Write integration report to `.artifacts/integration-report.md`
- Write 3 integration memory files to `.memory/`: delivery-checklist.md, project-metrics.md, lessons-learned.md
- Update deliveryStatus in status.json to `delivery-ready`, `needs-fixes`, or `blocked`

5. After each phase, if output is insufficient, re-run prompt optimization + re-dispatch with specific feedback.
6. Never skip a gate. Never skip prompt optimization. Never skip memory production. Never skip TDD verification.
