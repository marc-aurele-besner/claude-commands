# Claude Commands

Production-ready Claude AI commands for automating development workflows in Cursor IDE. From issue selection to PR merging, with built-in quality gates.

## Commands

### 🛠️ [@build](./build.md) - Full Development Workflow

Automates issue-to-PR workflow: selects issue, creates branch, implements with test-first approach, validates, and creates PR.

```bash
@build                    # Pick next issue automatically
@build --issue 42         # Work on specific issue
```

**Key features:** Auto issue selection, test-first development, validation loop (lint/test/typecheck/build), CI/CD updates, PR creation

**Quality gates:** 100% test coverage, all checks pass, up to 5 auto-fix attempts

### 🔀 [@merge](./merge.md) - Pull Request Review & Merge

Validates and merges PRs with comprehensive checks and automatic cleanup.

```bash
@merge                    # Merge current branch's PR
@merge --pr 42           # Merge specific PR
@merge --review-only     # Review without merging
```

**Key features:** CI validation, code review, conflict detection, automatic issue closing, branch cleanup

**Safety checks:** All CI passes, reviews approved, no conflicts, 100% coverage maintained

### 📦 [@audit](./audit.md) - Dependency Audit & Update

Security audits and safe dependency updates with full validation.

```bash
@audit                   # Audit and update dependencies
```

**Key features:** Security scanning, semver-aware updates, breaking change analysis, rollback strategy

**Update strategy:** Auto-apply patches, review minors, analyze majors, full validation

## Installation

```bash
# Clone repository
git clone https://github.com/marc-aurele-besner/claude-commands.git

# Use in Cursor IDE with @ symbol
@/path/to/claude-commands/build.md
@/path/to/claude-commands/merge.md
@/path/to/claude-commands/audit.md
```

## Prerequisites

- Cursor IDE with Claude integration
- Git configured
- GitHub CLI (`gh`) for @build and @merge
- Package manager (Bun/npm/yarn/pnpm)

## Usage

**Complete workflow:**
```bash
@build --issue 42        # Implement
@merge --pr 42          # Merge
@audit                  # Maintain
```

**Continuous development:**
```bash
@build                  # Auto-picks next issue
@merge                  # Merges when ready
```

## Philosophy

- **Test-first:** Write tests before implementation
- **Frequent commits:** After each logical unit of work
- **Quality gates:** 100% coverage, all checks pass, no shortcuts
- **Conservative:** Incremental changes, patch/minor preferred
- **Safe automation:** Auto-fix common issues, ask when uncertain

## Configuration

Auto-detected from repository or customize:
- Repository: From git remote
- Main branch: `main`
- Max validation attempts: 5
- Delete branch after merge: `true`

## Troubleshooting

**GitHub CLI:**
```bash
gh auth login
gh auth status
```

**Validation failures:**
- Review errors: `bun run lint`, `bun test`, `bun run typecheck`
- Fix and commit
- Resume: `@build --validate`

**Resume workflow:** Commands auto-detect in-progress work from branch name and state

## License

MIT License - see [LICENSE](./LICENSE)

## Credits

Created by [Marc-Aurele Besner](https://github.com/marc-aurele-besner)

---

Structured prompts for Claude in Cursor IDE with built-in quality gates and best practices.
