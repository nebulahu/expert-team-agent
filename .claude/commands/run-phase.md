Execute a single pipeline phase: $ARGUMENTS

Valid phase names: requirements, design, backend-dev, frontend-dev, qa-validation, code-review, integration

## Instructions

1. Read `.workflow/status.json` to check current progress
2. Validate that the requested phase's dependencies are all `completed`
   - If the phase is `requirements`, check that Gate 0 (tech-stack-confirmation) is `approved`
   - If the phase is `design`, check that Gate PRD Approval is `approved`
   - If not, report which dependencies/gates are blocking and stop
3. **PROMPT OPTIMIZATION** (MANDATORY — DO NOT SKIP):
   - Check if `.prompts/{phase-name}.md` already exists and was approved
   - If NOT: spawn `prompt-engineer` (from `.claude/agents/prompt-engineer.md`)
   - Prompt Engineer reads upstream artifacts + target agent definition + `.memory/` files
   - Prompt Engineer writes optimized prompt to `.prompts/{phase-name}.md`
   - Prompt Engineer presents summary → **WAIT for user approval**
4. Set the requested phase to `in-progress` in status.json
5. Spawn the appropriate subagent with the optimized prompt from `.prompts/{phase-name}.md`:
   - `requirements` → spawn `product-manager` from `.claude/agents/product-manager.md`
   - `design` → spawn `designer` from `.claude/agents/designer.md`
   - `backend-dev` → spawn `backend-dev` from `.claude/agents/backend-dev.md`
   - `frontend-dev` → spawn `frontend-dev` from `.claude/agents/frontend-dev.md`
   - `qa-validation` → spawn `qa-validator` from `.claude/agents/qa-validator.md`
   - `code-review` → spawn `code-reviewer` from `.claude/agents/code-reviewer.md`
   - `integration` → handle directly as team-leader (read all reports, produce integration report + 3 memory files)
6. After the subagent completes:
   a. Validate output artifacts against `.workflow/workflow.md` completion criteria
   b. **Verify memory files** for this phase exist in `.memory/`
   c. For backend-dev/frontend-dev: **Verify TDD order** — test files must exist and were written before implementation
7. Update status.json with the result (completed or needs-rework)
8. If needs-rework → re-run prompt optimization with feedback, then re-dispatch
9. Report what was produced, memory files created, and any issues found
