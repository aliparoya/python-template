# python-template

A [copier](https://copier.readthedocs.io/) template for Python projects. You answer a few questions, and it spits out a project with linting, type checking, tests, CI, and security scanning configured.

Uses the [Astral](https://astral.sh/) toolchain (uv, ruff, ty). CI runs on self-hosted GitHub Actions runners.

## Quick start

```bash
uvx copier copy gh:aliparoya/python-template my-project
cd my-project
uv sync --dev
make verify
```

Copier asks for a project name, Python version, and which optional features you want. After that, `make verify` and `make test` pass immediately.

## What's included

- hatchling build system, src layout
- ruff for linting and formatting (Google docstrings, security rules, isort)
- ty for type checking
- prek for pre-commit hooks (ruff, gitleaks, ty)
- pytest with async support (pytest-asyncio)
- pydantic v2 as a base dependency
- GitHub Actions CI (lint + test) and security scanning (dependency review, bandit via ruff, trivy, gitleaks)
- CodeRabbit config with assertive review profile
- CLAUDE.md with commands, architecture conventions, and standard toolkit
- .editorconfig, .gitleaks.toml, dependabot.yml, Makefile

## Optional features

| Flag | What it adds |
|-|-|
| `include_cli` | [Cyclopts](https://cyclopts.readthedocs.io/) CLI entrypoint with Pydantic type support |
| `include_mcp` | [FastMCP v3](https://gofastmcp.com) server with tool/resource examples |
| `include_docker` | Multi-stage Dockerfile (python-slim + uv, non-root user) |
| `include_pypi_publish` | Release workflow: build on tag push, publish to PyPI via trusted OIDC, GitHub release with git-cliff changelog |
| `include_docs` | MkDocs Material site with GitHub Pages deployment |

## Template variables

| Variable | Default | Notes |
|-|-|-|
| `project_name` | (required) | Package name, repo URL |
| `project_slug` | auto | Derived from project_name, underscored |
| `project_description` | (required) | One-liner for pyproject.toml and docs |
| `author_name` | (required) | |
| `author_email` | (required) | |
| `github_username` | AnvilCortex | Org or personal account |
| `python_version` | 3.12 | 3.11, 3.12, or 3.13 |
| `license` | Proprietary | MIT, Apache-2.0, or Proprietary |

## Opinions

The generated CLAUDE.md is opinionated:

- Async by default for I/O. Sync for pure computation.
- Fail fast. Raise on errors. Don't catch exceptions unless you can actually do something about them.
- One responsibility per file. No monoliths.
- Tests cover features, not lines. Five tests for five behaviors beats 280 that break on every refactor.
- Standard toolkit: polars (not pandas), httpx, throttled-py, Kreuzberg, MarkItDown, pydantic, dataframely.

## Updating a project

```bash
uvx copier update
```

Copier tracks which template version generated your project and merges in newer changes.

## Requirements

- [uv](https://docs.astral.sh/uv/)
- [copier](https://copier.readthedocs.io/) 9.0+ (`uvx copier copy ...`)
