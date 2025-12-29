# OpenSpec Extended

Custom [OpenCode](https://opencode.ai) slash commands that extend the core [OpenSpec](https://github.com/Fission-AI/openspec) workflow with enhanced review, proof-of-concept generation, and task reconciliation capabilities.

> **Note**: This package contains *extensions* only. Core OpenSpec commands (`/openspec-proposal`, `/openspec-apply`, `/openspec-archive`) are provided by the [OpenSpec CLI](https://github.com/Fission-AI/openspec).

## Why This Exists

AI agents working on OpenSpec changes can lose track of progress due to:

- **Crashes or interruptions** mid-implementation without updating task status
- **Context window limits** causing earlier tasks to be forgotten
- **Eager completion** - marking tasks done before implementation is verified
- **Skipped tasks** - jumping ahead and leaving gaps
- **Checkbox drift** - task.md says done, but code says otherwise

These commands address the gap between *what the spec claims* and *what actually exists*.

## Commands

| Command | When to Use | What It Does |
|---------|-------------|--------------|
| `/openspec-review <change>` | Before implementation | Deep validation with Context7 research, acceptance criteria checks, TDD readiness |
| `/openspec-poc <change>` | Before committing to full build | Create proof-of-concept with research documentation |
| `/openspec-status` | During/after implementation, after crashes | Audit and reconcile task progress against actual code |

## Installation

```bash
# Global installation (available in all projects)
cp command/*.md ~/.config/opencode/command/

# Project-specific installation
cp command/*.md /path/to/project/.opencode/command/
```

## Command Details

### `/openspec-review <change>`

Performs comprehensive validation of an OpenSpec change before implementation begins.

**What it does:**
- Locates and reads all spec files (proposal.md, design.md, tasks.md, specs/)
- Uses Context7 to verify documentation for every mentioned library/framework
- Validates acceptance criteria completeness (scenarios, edge cases, error paths)
- Checks compliance with core rules (security, testing, observability)
- Assesses TDD readiness (test strategy, testability, mock strategies)
- Identifies research gaps and missing requirements

**Output:** Structured review report with status, scores, critical issues, and recommendations.

```
/openspec-review my-feature-change
```

---

### `/openspec-poc <change>`

Creates a minimal proof-of-concept that validates the core technical approach before full implementation.

**What it does:**
- Analyzes spec to identify 2-3 critical features that prove the concept
- Researches best practices using Context7 and web search
- Documents architectural decisions with ADRs
- Creates structured POC directory with working code
- Synthesizes findings into recommendations for full implementation

**Output:** Working POC in `poc/<change>/`:
```
poc/<change>/
├── README.md           # Overview, setup, findings
├── RESEARCH.md         # Technology research
├── ARCHITECTURE.md     # Design decisions (ADRs)
├── src/                # Minimal implementation
├── tests/              # Basic validation tests
├── examples/           # Runnable demos
└── requirements.txt    # Dependencies
```

```
/openspec-poc my-feature-change
```

---

### `/openspec-status`

Audits and reconciles task progress across all open OpenSpec changes by verifying actual implementation state against checkbox claims.

**Problem it solves:**
- Tasks marked `[x]` but implementation is incomplete/missing
- Tasks marked `[ ]` but actually implemented (forgot to check)
- Tasks skipped (later tasks done, earlier ones not)
- Agent crashed mid-implementation, never updated status

**What it does:**
1. Discovers all active changes via `openspec list`
2. Parses `tasks.md` and extracts all tasks with their checkbox state
3. **Verifies "complete" tasks** - searches for actual implementation (file:line evidence)
4. **Verifies "incomplete" tasks** - checks if code exists but checkbox wasn't updated
5. **Identifies skipped tasks** - detects out-of-order execution
6. Generates correction plan with proposed diffs
7. **Asks for confirmation** before applying any changes
8. Produces reconciliation report

**Output:** Detailed audit with corrections and summary report.

```
/openspec-status
```

## Workflow Integration

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ /openspec-review│ --> │  /openspec-poc   │ --> │ /openspec-apply │
│ (validate spec) │     │ (prove approach) │     │   (implement)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                          │
                                                          v
                                                 ┌─────────────────┐
                                                 │ /openspec-status│
                                                 │  (reconcile)    │
                                                 └─────────────────┘
```

## Comparison with Similar Tools

This project fills a specific niche in the spec-driven development ecosystem:

| Feature | openspec-extended | [spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp) | [spec-kit](https://github.com/github/spec-kit) |
|---------|-------------------|-------------------|----------|
| **Task reconciliation** | Evidence-based verification with file:line proof | Programmatic status updates | No |
| **POC with research docs** | Full research + architecture documentation | No | Clarification workflow |
| **Crash recovery** | Designed for it | Dashboard-based | No |
| **Built on OpenSpec** | Yes (extension) | No (own format) | No (own format) |
| **Approval workflow** | No (uses OpenSpec flow) | Yes (dashboard) | No |

## Requirements

- [OpenCode CLI](https://opencode.ai)
- [OpenSpec CLI](https://github.com/Fission-AI/openspec) (`npm install -g @fission-ai/openspec`)
- Project with `openspec/` directory initialized
- Context7 MCP tools (for `/openspec-review` and `/openspec-poc`)

## License

MIT

## Related

- [OpenSpec](https://github.com/Fission-AI/openspec) - Core spec-driven development CLI
- [OpenCode](https://opencode.ai) - AI coding assistant
- [Context7](https://context7.com) - Documentation lookup MCP tools
