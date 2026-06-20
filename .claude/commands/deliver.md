Run delivery readiness check and produce the final integration report.

## Instructions

1. Read `.workflow/status.json` and verify ALL phases are `completed`
   - If any phase is not completed, report which ones are blocking and stop

2. Read all phase artifacts:
   - `.artifacts/pm/prd.md`, `.artifacts/pm/user-stories.md`, `.artifacts/pm/acceptance-criteria.md`
   - `.artifacts/design/information-architecture.md`, `.artifacts/design/ui-specs.md`, `.artifacts/design/interaction-flows.md`
   - `.artifacts/api-contracts/api-schema.yaml`
   - `.artifacts/frontend/implementation-notes.md`, `.artifacts/frontend/test-plan.md`
   - `.artifacts/backend/implementation-notes.md`, `.artifacts/backend/test-plan.md`
   - `.artifacts/qa/test-strategy.md`, `.artifacts/qa/test-cases.md`, `.artifacts/qa/defect-report.md`
   - `.artifacts/review/review-report.md`, `.artifacts/review/security-audit.md`

3. Read all optimized prompts from `.prompts/` directory:
   - Verify all 7 prompt files exist (requirements, design, backend-dev, frontend-dev, qa-validation, code-review, integration)

4. Perform delivery checks:
   - QA pass rate >= 90% (from defect-report.md summary)
   - Code Review verdict is APPROVED or only Medium/Low issues remain
   - No unresolved Critical or High defects
   - All acceptance criteria have corresponding test cases
   - Implementation matches design specs
   - TDD was followed for both backend and frontend (tests written before implementation)
   - ALL phase memory files exist in `.memory/` (17 total across all phases)
   - ALL 7 optimized prompt files exist in `.prompts/`

5. Write integration report to `.artifacts/integration-report.md`:
   ```
   # Integration Report
   ## Project: [name]
   ## Delivery Decision: READY | NEEDS_FIXES | BLOCKED

   ## Phase Summary
   [Brief status of each phase]

   ## Quality Metrics
   - QA Pass Rate: X%
   - Code Review Verdict: X
   - Critical Defects: X
   - High Defects: X

   ## Prompt Optimization Summary
   - Total prompts generated: X/7
   - [Brief notes on which prompts required re-optimization]

   ## Outstanding Issues
   [List any remaining issues that need attention]

   ## Recommendation
   [Deliver / Fix specific items / Block for major rework]
   ```

6. Update `deliveryStatus` in `.workflow/status.json` to `delivery-ready`, `needs-fixes`, or `blocked`
7. Report the delivery decision to the user
