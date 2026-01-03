<!--
SYNC IMPACT REPORT
==================
Version change: N/A → 1.0.0 (Initial ratification)
Modified principles: N/A (first version)
Added sections: Core Principles (5), Quality Gates, Issue Tracking, Governance
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md: ✅ Compatible (Constitution Check section exists)
  - .specify/templates/spec-template.md: ✅ Compatible (user stories with priorities align)
  - .specify/templates/tasks-template.md: ✅ Compatible (TDD workflow documented)
  - .specify/templates/checklist-template.md: ✅ Compatible (generic structure)
  - .specify/templates/agent-file-template.md: ✅ Compatible (no constitution references)
Follow-up TODOs: None
-->

# Stasher Constitution

## Core Principles

### I. API-First with Test-Driven Development

Every feature follows this mandatory workflow:

1. **Define the API contract** in `api/openapi.yaml` - this is the source of truth
2. **Design the data model** - entities, relationships, and schemas
3. **Implement stubs** - empty/no-op implementations that satisfy the contract
4. **Write failing tests** - tests that validate the desired functionality
5. **Implement functionality** - only enough code to make tests pass

This principle is NON-NEGOTIABLE. No implementation work begins until the contract and
data model are defined and approved. The OpenAPI specification drives all backend and
CLI development.

### II. Simplicity (YAGNI)

Start with the minimal viable solution. Do not add features, abstractions, or
complexity until they are explicitly required.

- The best code is no code - delete before adding
- No speculative features or "future-proofing"
- Simple, readable solutions over clever optimizations
- Iterate: ship the smallest working version, then enhance based on feedback

Complexity MUST be justified in writing before introduction. If you cannot explain
why a simpler approach is insufficient, use the simpler approach.

### III. Monorepo Cohesion

All code lives in a single repository with shared tooling and consistent conventions as defined in the README.md file:

- **uv** for Python package management across all packages
- **Taskfile** for all build, test, and run commands
- **Consistent structure**: `backend/`, `cli/`, `packages/`, `api/`, `infra/`
- **Shared configuration**: ruff, mypy, pytest settings in root `pyproject.toml`
- **Workspace members**: All Python packages use uv workspaces

Cross-package dependencies MUST use workspace references. No external publishing of
internal packages without explicit approval.

### IV. Type Safety

Static typing is enforced throughout the codebase:

- **mypy strict mode** for all Python code
- **Pydantic** for runtime validation at system boundaries
- **Type annotations** required for all function signatures
- **No `Any` types** without documented justification

Type errors are build failures. The CI pipeline MUST reject code with type errors.

### V. Infrastructure as Code

All infrastructure is defined in version control and reproducible:

- **Fly.io configuration** in `infra/fly.toml`
- **Local services** via `infra/docker-compose.yml`
- **Database migrations** managed through Alembic
- **No manual infrastructure changes** - all changes via code and deploys

Environment-specific secrets are managed through platform secret stores, never
committed to the repository.

## Quality Gates

All code changes MUST pass these gates before merge:

| Gate | Command | Requirement |
|------|---------|-------------|
| Tests | `task test` | All tests pass |
| Linting | `uv run ruff check .` | No lint errors |
| Formatting | `uv run ruff format --check .` | Code is formatted |
| Type Check | `uv run mypy backend cli` | No type errors |
| Code Review | GitHub PR | At least one approval |

Pre-commit hooks enforce linting and formatting. Never skip or disable hooks.

Quality gates run in CI on every push and are required for merge.

** DO NOT ** delete tests, or ignore tests with the excuse that the problem already existed. Fix the code to make sure all tests are passing. Ask Amritansh for help if you get stuck

## Issue Tracking

Work is tracked using the Beads issue system (`bd` commands):

- **All non-trivial work** MUST have an associated issue
- **Issues track progress** through statuses: open → in-progress → closed
- **Dependencies** between issues are explicit and enforced
- **Session completion** requires syncing issues: `bd sync && git push`

When ending a work session:
1. File issues for remaining work
2. Run quality gates
3. Update issue statuses
4. Push to remote - work is NOT complete until `git push` succeeds

More details in Landing the Plane (Session Completion) in Agents.md

## Governance

This constitution supersedes all other development practices for the Stasher project.

**Amendment Process**:
1. Propose changes via PR with rationale
2. Document impact on existing code and workflows
3. Update dependent templates if principles change
4. Increment version according to semver:
   - MAJOR: Principle removals or incompatible redefinitions
   - MINOR: New principles or materially expanded guidance
   - PATCH: Clarifications, wording, non-semantic refinements

**Compliance**:
- All PRs MUST verify compliance with these principles
- The Constitution Check in plan templates gates feature development
- Violations require documented justification in Complexity Tracking

**Version**: 1.0.0 | **Ratified**: 2026-01-02 | **Last Amended**: 2026-01-02
