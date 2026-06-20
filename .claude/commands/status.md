Check the current pipeline progress and report status.

## Instructions

1. Read `.workflow/status.json`
2. Display a formatted progress report:

```
=== ExpertTeam Pipeline Status ===
Project: [project name]
Started: [createdAt]

Gates:
[✅/⏳] Tech Stack Confirmation   (approved/pending)
[✅/⏳] PRD Approval            (approved/pending)

Phase Progress:
[✅/🔄/⏳/❌] requirements    (product-manager)    memories: X/3
[✅/🔄/⏳/❌] design          (designer)            memories: X/3
[✅/🔄/⏳/❌] backend-dev     (backend-dev)         memories: X/3
[✅/🔄/⏳/❌] frontend-dev    (frontend-dev)        memories: X/3
[✅/🔄/⏳/❌] qa-validation   (qa-validator)         memories: X/2
[✅/🔄/⏳/❌] code-review     (code-reviewer)        memories: X/2
[✅/🔄/⏳/❌] integration     (team-leader)          memories: X/3

Delivery Status: [not-started / delivery-ready / needs-fixes / blocked]
```

Legend: ✅=completed/approved, 🔄=in-progress, ⏳=pending, ❌=needs-rework

3. For completed phases, verify the expected artifact files AND memory files exist
4. List any missing artifacts or memory files
5. Show which phases are currently unblocked (all dependencies met + gates approved, ready to run)
6. Show total memory file count: X/17 produced
