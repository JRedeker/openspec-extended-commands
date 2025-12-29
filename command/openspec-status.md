---
name: openspec-status
description: Audit and reconcile task progress across all open OpenSpec changes by verifying actual implementation state.
agent: general
---

# OpenSpec Status Reconciliation

You are performing a **careful audit and reconciliation** of task progress across all open OpenSpec changes.

## Problem This Solves

Task tracking can drift from reality when:
- Tasks are marked complete but implementation is incomplete
- Tasks are skipped and never revisited
- Phases are done out of order
- Agent crashes mid-implementation without updating status
- Checkbox updates are forgotten during rapid development

## Reconciliation Process

Track ALL audit steps as TODOs. Be **methodical and thorough** - never skip verification.

### Phase 1: Discovery
1. Run `openspec list` to get all active changes
2. For each change, read:
   - `openspec/changes/<change>/tasks.md` - current task state
   - `openspec/changes/<change>/proposal.md` - scope and goals
   - `openspec/changes/<change>/specs/*/spec.md` - requirements

Create a tracking table:

| Change | Total Tasks | Marked Complete | Marked Incomplete | Status |
|--------|-------------|-----------------|-------------------|--------|
| [name] | X | Y | Z | [AUDITING] |

### Phase 2: Per-Change Deep Audit
For EACH active change, perform these steps IN ORDER:

#### 2.1 Parse Current Task State
Extract every task from `tasks.md`:
- Task ID (e.g., 1.2.3)
- Description
- Current checkbox state (`[x]` or `[ ]`)
- Any status annotations

#### 2.2 Verify "Complete" Tasks
For EACH task marked `[x]` complete:

1. **Locate the implementation**: Find the actual code/files that should exist
2. **Verify it exists**: Use `glob`, `grep`, or `read` to confirm
3. **Verify it works**: Check for obvious issues (syntax errors, missing imports, incomplete functions)
4. **Check test coverage**: If task mentions tests, verify they exist and pass

**Verification Evidence Required:**
```markdown
- [x] Task 1.2.3: Implement user authentication
  - **Verified**: `src/auth/handler.py:45-120` exists
  - **Tests**: `tests/test_auth.py` - 5 tests passing
  - **Status**: CONFIRMED COMPLETE
```

OR if issues found:
```markdown
- [x] Task 1.2.3: Implement user authentication  
  - **Issue**: File exists but `verify_token()` is stubbed (line 78: `pass # TODO`)
  - **Status**: INCOMPLETE - revert to [ ]
```

#### 2.3 Verify "Incomplete" Tasks
For EACH task marked `[ ]` incomplete:

1. **Check if actually done**: Search for implementation that matches the task
2. **Check if partially done**: Look for partial implementations or TODOs
3. **Check dependencies**: Are prerequisite tasks actually complete?

**If found already implemented:**
```markdown
- [ ] Task 2.1.1: Add logging middleware
  - **Found**: `src/middleware/logging.py` fully implements this
  - **Status**: COMPLETE - update to [x]
```

#### 2.4 Identify Skipped Tasks
Look for patterns indicating skipped work:
- Later tasks marked complete while earlier ones are incomplete
- Phases marked complete with incomplete subtasks
- Dependencies violated (Task B done, but Task A it depends on is not)

```markdown
### Skipped Task Analysis: [change-name]

| Task | Status | Issue |
|------|--------|-------|
| 1.2 | [ ] | Skipped - Task 1.3, 1.4, 1.5 all marked [x] |
| 2.1 | [ ] | Dependency of 2.3 [x] - but 2.1 was never done |
```

#### 2.5 Check Phase Integrity
For each phase/section in tasks.md:
- Are all subtasks accounted for?
- Is the phase order logical?
- Are there orphaned tasks (no clear phase)?

### Phase 3: Generate Corrections
For each change, produce a **correction plan**:

```markdown
## Corrections Needed: [change-name]

### Tasks to Mark Complete (were done but unchecked)
- [ ] → [x] Task 1.2.3: [reason - found at file:line]

### Tasks to Mark Incomplete (were checked but not done)
- [x] → [ ] Task 2.1.1: [reason - implementation missing/incomplete]

### Skipped Tasks Requiring Attention
- Task 1.4: Was skipped, needs to be done before continuing
- Task 2.2: Partially implemented, needs completion

### Out-of-Order Work Detected
- Phase 3 started before Phase 2 complete
- Recommend: Complete Phase 2 tasks [2.3, 2.5] before continuing Phase 3
```

### Phase 4: Apply Corrections
**IMPORTANT**: Ask for confirmation before making changes.

For each change with corrections:
1. Show the proposed `tasks.md` diff
2. Wait for user approval
3. Apply the checkbox updates
4. Add a status comment with timestamp:

```markdown
<!-- Status reconciliation performed: YYYY-MM-DD HH:MM -->
<!-- Corrections: X tasks marked complete, Y tasks marked incomplete -->
<!-- Skipped tasks identified: Z -->
```

### Phase 5: Summary Report
Generate a final reconciliation report:

```markdown
## OpenSpec Status Reconciliation Report

**Audit Date**: YYYY-MM-DD HH:MM
**Changes Audited**: X

### Summary by Change

| Change | Before | After | Corrections | Skipped Tasks |
|--------|--------|-------|-------------|---------------|
| [name] | 15/30 | 18/30 | +3 ✓, -0 | 2 identified |

### Critical Issues Found
1. **[change-name]**: [description of serious issue]

### Skipped Tasks Requiring Immediate Attention
| Change | Task | Description | Priority |
|--------|------|-------------|----------|
| [name] | 1.4 | [desc] | HIGH |

### Recommendations
1. [Specific recommendation]

### Next Steps
For each change with skipped tasks, run:
- `openspec show <change> --json` to review full context
- Address skipped tasks before continuing new work
```

## Output Requirements

1. **Use TODOs**: Track every audit step
2. **Verify everything**: Never assume - always check the actual files
3. **Be conservative**: When uncertain, mark as incomplete (safer to re-verify than ship broken)
4. **Document evidence**: Every status change needs file:line evidence
5. **Ask before changing**: Never auto-apply corrections without user approval
6. **Preserve history**: Add reconciliation comments to tasks.md

## Reference Commands
```bash
openspec list                           # List all active changes with current progress
openspec show <change> --json           # Full change context
openspec view                           # Interactive dashboard
rg -n "\- \[[ x]\]" openspec/changes/   # Find all checkboxes
rg -n "TODO|FIXME|HACK" src/            # Find incomplete implementations
```

## Rules Compliance
- **P01 Security**: Require confirmation before modifying files
- **P02 Collaboration**: Show corrections plan, wait for approval
- **P07 Verify**: Prove task completion with actual file evidence
- **P08 Clarify**: Flag ambiguous task states for user decision
- **P17 Track-Progress**: Update todos in real-time during audit
