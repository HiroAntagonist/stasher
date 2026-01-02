# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Stasher is a monorepo SaaS application with a Python/FastAPI backend and a Typer CLI. Uses uv for Python package management and Taskfile for commands.

## Directory Structure
```text
├── Agents.md             # Context for AI Agents
├── Taskfile.yml          # Command runner
├── pyproject.toml        # Workspace root
├── infra/                # Infrastructure to define resources
├── api/                  # OpenAPI Spec - Source of Truth
├── packages/             # Shared Code Libraries
├── cli/                  # Management CLI
│   └── src/cli/          # CLI Source
└── backend/              # Backend Service
    └── src/backend/      # Backend Source
```

## Key Files

- `Taskfile.yml` - Command runner (use `task <command>`)
- `pyproject.toml` - Root workspace config, shared dev dependencies, ruff/mypy/pytest settings
- `api/openapi.yaml` - API specification (source of truth)
- `backend/pyproject.toml` - Backend dependencies (FastAPI, SQLAlchemy, Alembic)
- `cli/pyproject.toml` - CLI dependencies (Typer, httpx, rich)

## Code Conventions
- **Infra**: Defined in `infra/` (Fly.io/Docker).
- **API**: defined in `api/openapi.yaml`. This is the source of truth.
- **Tasks**: Use `Taskfile.yml` for all build/test/run commands.

## Commands

```bash
# Setup
task setup              # Install all dependencies (runs uv sync)

# Development
task dev                # Start development server (runs backend)
uv run uvicorn backend.main:app --reload --port 8080  # Run backend directly

# Testing
task test               # Run all tests
uv run pytest           # Run tests directly
uv run pytest backend/tests/test_example.py -v  # Run single test file
uv run pytest -k "test_name"  # Run specific test by name

# Linting/Formatting (via pre-commit)
uv run ruff check .     # Lint
uv run ruff format .    # Format
uv run mypy backend cli # Type check

# CLI
uv run stasher-cli --help  # Run the management CLI

# Database
task db:migrate         # Run migrations
docker compose -f infra/docker-compose.yml up -d  # Start Postgres/Redis
```

## Architecture

- **Monorepo with uv workspaces**: Root `pyproject.toml` defines workspace members (`backend`, `cli`)
- **API-first**: `api/openapi.yaml` is the source of truth for the API contract
- **Backend**: FastAPI app in `backend/src/backend/`, entry point is `main.py:app`
- **CLI**: Typer app in `cli/src/cli/`, entry point is `main.py:app`, installed as `stasher-cli`
- **Infrastructure**: Fly.io deployment config in `infra/fly.toml`, local services in `infra/docker-compose.yml`

## Landing the Plane (Session Completion) VERY IMPORTANT

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd sync
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds


## Current Context
(Use this section to store temporary notes for the AI)
