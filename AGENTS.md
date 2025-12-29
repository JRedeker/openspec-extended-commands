# OpenSpec Extended - Agent Instructions

This file provides guidance for AI agents working with the OpenSpec Extended commands.

## Overview

These slash commands extend the core OpenSpec workflow to address common failure modes in AI-assisted development:

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `/openspec-review <change>` | Validate spec completeness | Before implementation |
| `/openspec-poc <change>` | Prove technical approach | Before committing to full build |
| `/openspec-status` | Reconcile task progress | During/after implementation, after crashes |

## Command Behaviors

### `/openspec-review <change>`

**Agent behavior:**
1. Read all spec files for the change
2. Use Context7 (`resolve-library-id` → `get-library-docs`) for EVERY technology mentioned
3. Validate acceptance criteria have complete scenarios
4. Check rules compliance against `~/.config/opencode/rules.yaml`
5. Assess TDD readiness
6. Output a structured review report

**Critical requirements:**
- Never skip Context7 lookups - documentation verification is mandatory
- Be specific about issues (file:line references)
- Every issue must have an actionable remediation

**Output format:** Structured markdown report with scores and recommendations.

---

### `/openspec-poc <change>`

**Agent behavior:**
1. Analyze spec to identify 2-3 core proof points
2. Research technologies using Context7 and web search BEFORE coding
3. Document architectural decisions in ADRs
4. Create minimal working implementation
5. Include runnable demos and basic tests
6. Synthesize findings into recommendations

**Critical requirements:**
- Research FIRST, implement SECOND
- Keep scope minimal - only prove the concept works
- Working code is mandatory - POC must actually run
- Document all decisions with rationale

**Output structure:**
```
poc/<change>/
├── README.md           # Setup and findings
├── RESEARCH.md         # Technology research
├── ARCHITECTURE.md     # Design decisions (ADRs)
├── src/                # Minimal implementation
├── tests/              # Basic validation
└── examples/           # Runnable demos
```

---

### `/openspec-status`

**Agent behavior:**
1. Run `openspec list` to discover active changes
2. For EACH change, parse `tasks.md` completely
3. For EACH task marked `[x]`:
   - Search for the actual implementation
   - Verify it exists and is complete
   - Document evidence (file:line)
4. For EACH task marked `[ ]`:
   - Check if it was actually implemented but unchecked
5. Identify skipped tasks (later tasks done, earlier ones not)
6. Generate correction plan
7. **ASK FOR CONFIRMATION** before applying changes
8. Output reconciliation report

**Critical requirements:**
- NEVER assume - always verify with actual file searches
- Be conservative: when uncertain, mark incomplete (safer to re-verify)
- Every status change needs file:line evidence
- NEVER auto-apply corrections without user approval

**Verification patterns:**
```bash
# Find implementation
glob "src/**/*.py" | grep -l "function_name"
read src/module/file.py  # Verify implementation exists

# Check for incomplete markers
grep -r "TODO|FIXME|pass|raise NotImplementedError" src/

# Verify tests
pytest tests/test_feature.py -v
```

## Task Tracking

All commands MUST use the TodoWrite tool to track progress. This is non-negotiable.

**Pattern:**
```
1. Create todos for each phase/step
2. Mark todo as in_progress when starting
3. Mark todo as completed IMMEDIATELY when done (don't batch)
4. Only have ONE todo in_progress at a time
```

## Common Failure Modes to Avoid

### 1. Skipping Research
❌ **Wrong:** Jump straight to implementation
✅ **Right:** Use Context7 and web search first, document findings

### 2. Forgetting to Update Tasks
❌ **Wrong:** Implement multiple tasks, update checkboxes at the end
✅ **Right:** Update checkbox immediately after completing each task

### 3. Assuming Task Completion
❌ **Wrong:** Trust checkbox state without verification
✅ **Right:** Always verify implementation exists before confirming complete

### 4. Over-scoping POCs
❌ **Wrong:** Build production-ready implementation in POC
✅ **Right:** Minimal code that proves the concept works

### 5. Vague Reviews
❌ **Wrong:** "The spec looks incomplete"
✅ **Right:** "Missing error scenario for `validate_input()` at proposal.md:45"

## Integration Points

### With Core OpenSpec Commands

These commands complement (not replace) core OpenSpec:

```
/openspec-proposal  →  /openspec-review  →  /openspec-poc  →  /openspec-apply  →  /openspec-status  →  /openspec-archive
     ↑                      ↑                    ↑                  ↑                    ↑                    ↑
  Create spec         Validate spec      Prove approach      Implement           Reconcile            Complete
```

### With OpenSpec CLI

Use these CLI commands for context:
```bash
openspec list                    # Active changes with progress
openspec show <change> --json    # Full change context
openspec view                    # Interactive dashboard
openspec validate <change>       # Validation checks
```

### With Context7

For `/openspec-review` and `/openspec-poc`:
```
1. resolve-library-id("<library-name>")  # Get Context7 ID
2. get-library-docs("<context7-id>", "<query>")  # Fetch docs
```

### With Rules

Commands enforce rules from `~/.config/opencode/rules.yaml`:
- P01: Security (confirmation required)
- P02: Collaboration (propose, then execute)
- P07: Verify (evidence-based)
- P08: Clarify (flag ambiguities)
- P11: Lifecycle (research → plan → implement → verify)
- P12: Dependencies (verify versions)
- P17: Track-Progress (use todos)

## Recovery Scenarios

### After a Crash
```
/openspec-status
```
This will audit all changes, identify where you left off, and reconcile task state.

### After Context Loss
```
/openspec-status
openspec show <change> --json
```
Review the reconciliation report, then use `openspec show` to rebuild context.

### Before Major Implementation
```
/openspec-review <change>
/openspec-poc <change>
```
Validate the spec is complete and prove the approach before investing in full implementation.

## Output Expectations

| Command | Primary Output | Secondary Output |
|---------|----------------|------------------|
| `/openspec-review` | Review report (markdown) | Proposed spec edits if issues found |
| `/openspec-poc` | Working POC in `poc/<change>/` | Recommendations for full implementation |
| `/openspec-status` | Reconciliation report | Corrected `tasks.md` (after approval) |
