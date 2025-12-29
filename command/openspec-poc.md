---
name: OpenSpec POC
description: Create a proof of concept implementing core functionality from an OpenSpec with best-practice research and tech-stack documentation.
agent: general
---

# OpenSpec Proof of Concept

You are creating a **proof of concept (POC)** for the OpenSpec change: `$ARGUMENTS`

## POC Objective

Build a minimal, working implementation that validates the core technical approach while documenting best practices and architectural decisions.

## POC Framework

Follow this comprehensive process, tracking all items as TODOs:

### Phase 1: Spec Analysis & Scope Definition
1. **Locate the spec**: Find and read `openspec/changes/$ARGUMENTS/proposal.md`, `design.md`, and `tasks.md`
2. **Read capability specs**: Check `openspec/changes/$ARGUMENTS/specs/*/spec.md` for all capability deltas
3. **Review project context**: Read `openspec/project.md` for project-level requirements
4. **Identify core functionality**: Extract the 2-3 most critical features that prove the concept works
5. **Define POC scope**: Document what IS and IS NOT in scope for the POC

```markdown
## POC Scope: $ARGUMENTS

### In Scope (Core Proof Points)
1. [Critical feature that validates the approach]
2. [Core integration or pattern to prove]
3. [Key technical challenge to solve]

### Out of Scope (Deferred to Full Implementation)
- [ ] [Feature deferred]
- [ ] [Edge case handling]
- [ ] [Production hardening]
```

### Phase 2: Technology Research (Use Context7 + Web Search)
For EVERY library, framework, or technology in the spec:

1. **Resolve documentation**: Use `resolve-library-id` then `get-library-docs` via Context7
2. **Research best practices**: Search for current best practices, patterns, and anti-patterns
3. **Check compatibility**: Verify version compatibility with project requirements
4. **Evaluate alternatives**: If multiple approaches exist, research pros/cons of each
5. **Find reference implementations**: Look for example code, tutorials, or similar projects

Document findings in a research summary:

```markdown
## Technology Research: $ARGUMENTS

### Core Technologies
| Technology | Version | Purpose | Docs Verified | Notes |
|------------|---------|---------|---------------|-------|
| [lib/framework] | X.Y.Z | [role in POC] | [yes/no] | [key findings] |

### Best Practices Identified
1. **[Pattern/Practice]**: [Description and source]

### Anti-Patterns to Avoid
1. **[Anti-pattern]**: [Why to avoid and alternative]

### Reference Implementations Reviewed
- [Link/source]: [What was learned]
```

### Phase 3: Architecture & Design Decisions
Before writing code, document key decisions:

1. **Architectural approach**: How will components interact?
2. **Data flow**: How does data move through the system?
3. **Error handling strategy**: How will failures be managed?
4. **Testing approach**: How will the POC be validated?

Create an Architecture Decision Record (ADR):

```markdown
## POC Architecture: $ARGUMENTS

### Component Diagram
[Describe or draw the main components and their relationships]

### Key Design Decisions

#### Decision 1: [Title]
- **Context**: [Why this decision is needed]
- **Options Considered**:
  1. [Option A]: [pros/cons]
  2. [Option B]: [pros/cons]
- **Decision**: [Chosen approach]
- **Rationale**: [Why this was chosen]
- **Consequences**: [Trade-offs accepted]

### Data Flow
1. [Step 1]: [Description]
2. [Step 2]: [Description]
...
```

### Phase 4: POC Directory Structure
Create a dedicated POC directory with clear organization:

```
poc/$ARGUMENTS/
├── README.md              # POC overview, setup, and findings
├── RESEARCH.md            # Technology research documentation
├── ARCHITECTURE.md        # Design decisions and diagrams
├── src/                   # POC source code
│   ├── __init__.py
│   └── [modules...]
├── tests/                 # Minimal validation tests
│   └── test_core.py
├── examples/              # Usage examples and demos
│   └── demo.py
└── requirements.txt       # Dependencies (or pyproject.toml)
```

### Phase 5: Implementation (Core Functionality Only)
Implement the POC following these principles:

1. **Minimal viable code**: Only implement what proves the concept
2. **Clear documentation**: Comment non-obvious decisions inline
3. **Working examples**: Include runnable demos
4. **Basic tests**: Prove the core functionality works

Implementation checklist:
- [ ] Core data structures defined
- [ ] Primary happy-path implemented
- [ ] Basic error handling (not comprehensive)
- [ ] At least one integration point proven
- [ ] Demo script that shows it working

### Phase 6: Validation & Demo
Prove the POC works:

1. **Run tests**: Ensure core tests pass
2. **Execute demo**: Run the demo script and capture output
3. **Document edge cases found**: Note any issues discovered
4. **Performance sanity check**: Basic timing if relevant

```bash
# Example validation commands
cd poc/$ARGUMENTS
python -m pytest tests/ -v
python examples/demo.py
```

### Phase 7: Findings & Recommendations
Synthesize learnings into actionable recommendations:

```markdown
## POC Findings: $ARGUMENTS

### Summary
- **POC Status**: [VALIDATED | PARTIALLY_VALIDATED | BLOCKED]
- **Core Concept Proven**: [Yes/No with explanation]
- **Estimated Complexity**: [Low | Medium | High]
- **Recommended Approach**: [Summary]

### What Worked Well
1. [Finding with evidence]

### Challenges Discovered
1. [Challenge]: [Impact and mitigation]

### Recommendations for Full Implementation
1. **[Area]**: [Specific recommendation]

### Spec Updates Needed
Based on POC findings, the following spec changes are recommended:
- [ ] [Spec change 1]
- [ ] [Spec change 2]

### Dependencies Validated
| Dependency | Version Tested | Status | Notes |
|------------|----------------|--------|-------|
| [lib] | X.Y.Z | [works/issues] | [details] |

### Risks Identified
1. **[Risk]**: [Description and mitigation strategy]

### Next Steps
1. [Immediate action]
2. [Follow-up action]
```

## Output Requirements

1. **Use TODOs**: Track all POC steps as todos
2. **Research first**: Use Context7 and web search before implementing
3. **Document decisions**: Every architectural choice must be documented with rationale
4. **Working code**: The POC must actually run and demonstrate the concept
5. **Actionable findings**: Conclude with specific recommendations for the full implementation
6. **Update the spec**: If POC reveals issues, propose specific spec edits

## Reference Commands
- `openspec show $ARGUMENTS --json --deltas-only` - Get full spec context
- `openspec validate $ARGUMENTS --strict` - Run validation
- `mkdir -p poc/$ARGUMENTS/{src,tests,examples}` - Create POC structure

## Rules Compliance (from ~/.config/opencode/rules.yaml)
- **P02 Collaboration**: Propose POC plan before executing
- **P07 Verify**: Prove with tests/demos, don't assume it works
- **P11 Lifecycle**: Follow Understand -> Research -> Plan -> Implement -> Verify
- **P12 Dependencies**: Verify versions and compatibility before using
- **P13 Minimize-Debt**: Keep POC simple, avoid over-engineering
- **P16 Docs-First**: Document research and decisions as you go
- **P19 Simplicity**: Prefer simple, clear implementations
