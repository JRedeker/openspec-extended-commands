---
name: openspec-review
description: Comprehensive validation and review of a spec with research, acceptance criteria, and TDD verification.
agent: general
---

# OpenSpec Comprehensive Review

You are performing a **deep review** of the OpenSpec change: `$ARGUMENTS`

## Review Framework

Follow this comprehensive review process, tracking all items as TODOs:

### Phase 1: Spec Discovery & Context
1. **Locate the spec**: Find and read `openspec/changes/$ARGUMENTS/proposal.md`, `design.md`, and `tasks.md`
2. **Read related specs**: Check `openspec/changes/$ARGUMENTS/specs/*/spec.md` for all capability deltas
3. **Review project context**: Read `openspec/project.md` for project-level requirements
4. **Check existing implementation**: Run `openspec show $ARGUMENTS --json` for full context

### Phase 2: Documentation Research (Use Context7)
For EVERY library, framework, or technology mentioned in the spec:
1. Use `resolve-library-id` to find the Context7 library ID
2. Use `get-library-docs` to fetch current documentation
3. **Verify version compatibility** with project requirements (Python 3.13, Pydantic v2, FastAPI)
4. **Check for breaking changes** in recent versions
5. **Validate API patterns** match documented best practices
6. Document any discrepancies between spec and current library docs

### Phase 3: Acceptance Criteria Validation
Verify the spec has **complete acceptance criteria**:

1. **Requirements Check** (for each requirement):
   - [ ] Has clear, testable success criteria
   - [ ] Has at least one `#### Scenario:` with Given/When/Then
   - [ ] Scenarios cover happy path AND error cases
   - [ ] Edge cases are documented
   - [ ] Performance requirements specified (if applicable)

2. **Missing Scenarios** - Identify and draft scenarios for:
   - Error handling paths
   - Boundary conditions
   - Concurrent access scenarios
   - Degradation/fallback behavior
   - Security considerations

### Phase 4: Core Rules Compliance
Validate against `~/.config/opencode/rules.yaml`:

| Rule | Status | Evidence |
|------|--------|----------|
| **P01 Security** | | Least privilege enforced? |
| **P02 Collaboration** | | Plan proposed before execution? |
| **P05 Ship-Complete** | | Tests, observability, feature flags specified? |
| **P06 Atomic-Commits** | | Tasks are atomic and verifiable? |
| **P07 Verify** | | Each task has verification criteria? |
| **P08 Clarify** | | Ambiguities identified and resolved? |
| **P11 Lifecycle** | | Follows Understand -> Research -> Plan -> Implement -> Verify? |
| **P12 Dependencies** | | Versions, compatibility, security verified? |
| **P13 Minimize-Debt** | | Simplest solution proposed? |
| **P14 Observability** | | Logging, metrics, tracing specified? |
| **P16 Docs-First** | | Documentation plan included? |
| **P19 Simplicity** | | Avoids over-engineering? |

### Phase 5: TDD Readiness
Verify the spec supports Test-Driven Development:

1. **Test Strategy**:
   - [ ] Unit test targets identified for each component
   - [ ] Integration test boundaries defined
   - [ ] Acceptance test scenarios mapped to requirements
   - [ ] Mock/stub strategy for external dependencies

2. **Test File Locations**:
   - [ ] Test paths follow project conventions (`tests/unit/`, `tests/integration/`, `tests/acceptance/`)
   - [ ] Test markers specified (`@pytest.mark.unit`, `@pytest.mark.integration`, etc.)

3. **Testability**:
   - [ ] Dependencies are injectable
   - [ ] Side effects are isolated
   - [ ] Async code is properly testable

### Phase 6: Research Gaps
Identify what additional research is needed:

1. **External API Research**:
   - Are all external APIs documented?
   - Are rate limits known?
   - Is error handling specified?

2. **Performance Research**:
   - Are baseline performance requirements established?
   - Is there load testing criteria?

3. **Security Research**:
   - Are authentication/authorization requirements clear?
   - Are sensitive data handling requirements specified?

### Phase 7: Final Assessment

Generate a **REVIEW REPORT** with:

```markdown
## OpenSpec Review: $ARGUMENTS

### Summary
- **Overall Status**: [APPROVED | NEEDS_REVISION | BLOCKED]
- **Completeness**: X/10
- **TDD Readiness**: X/10
- **Rules Compliance**: X/22

### Critical Issues
1. [Issue description and remediation]

### Recommendations
1. [Improvement suggestion]

### Missing Items
- [ ] [Item to add]

### Documentation Verified
- [Library]: Version X.Y.Z compatible, [notes]

### Next Steps
1. [Action item]
```

## Output Requirements

1. **Use TODOs**: Track all review steps as todos
2. **Be thorough**: Check Context7 for EVERY technology mentioned
3. **Be specific**: Quote exact locations of issues (file:line)
4. **Be actionable**: Every issue must have a remediation path
5. **Update the spec**: If issues are found, propose specific edits to fix them

## Reference Commands
- `openspec show $ARGUMENTS --json --deltas-only` - Get full spec context
- `openspec validate $ARGUMENTS --strict` - Run validation
- `rg -n "Requirement:|Scenario:" openspec/changes/$ARGUMENTS/` - Find all requirements
