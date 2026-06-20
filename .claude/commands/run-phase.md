Execute a single pipeline phase: $ARGUMENTS

Valid phase names: requirements, design, backend-dev, frontend-dev, qa-validation, code-review, integration

## Instructions

1. Read `.workflow/status.json` to check current progress
2. Validate that the requested phase's dependencies are all `completed`
   - If the phase is `requirements`, check that Gate 0 (tech-stack-confirmation) is `approved`
   - If the phase is `design`, check that Gate PRD Approval is `approved`
   - If not, report which dependencies/gates are blocking and stop
3. Set the requested phase to `in-progress` in status.json
4. Spawn the appropriate subagent based on the phase:
   - `requirements` → spawn `product-manager` from `.claude/agents/product-manager.md`
   - `design` → spawn `designer` from `.claude/agents/designer.md`
   - `backend-dev` → spawn `backend-dev` from `.claude/agents/backend-dev.md`
   - `frontend-dev` → spawn `frontend-dev` from `.claude/agents/frontend-dev.md`
   - `qa-validation` → spawn `qa-validator` from `.claude/agents/qa-validator.md`
   - `code-review` → spawn `code-reviewer` from `.claude/agents/code-reviewer.md`
   - `integration` → handle directly as team-leader (read all reports, produce integration report + 3 memory files)
5. After the subagent completes:
   a. Validate output artifacts against `.workflow/workflow.md` completion criteria
   b. **Verify memory files** for this phase exist in `.memory/`
   c. For backend-dev/frontend-dev: **Verify TDD order** — test files must exist and were written before implementation
6. Update status.json with the result (completed or needs-rework)
7. Report what was produced, memory files created, and any issues found
