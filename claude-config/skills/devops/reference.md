# DevOps Reference Configs

Concrete configuration snippets for each DevOps tool. Copy and adapt to the project.

## pyproject.toml

Minimal modern Python project config:

```toml
[project]
name = "my-project"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = []

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.backends"

# --- Dev dependencies (PEP 735) ---
[dependency-groups]
check = [
    "pytest>=9.0",
    "pytest-cov>=7.0",
    "pytest-xdist>=3.8",
    "pytest-mock>=3.15",
    "ruff>=0.14",
    "bandit>=1.9",
]

# --- Ruff (lint + format) ---
[tool.ruff]
fix = true
line-length = 88
target-version = "py312"

[tool.ruff.format]
docstring-code-format = true

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM", "RUF"]
# E: pycodestyle errors
# F: pyflakes (logic errors)
# I: isort (import sorting)
# UP: pyupgrade (modern syntax)
# B: bugbear (common gotchas)
# SIM: simplify (unnecessary complexity)
# RUF: ruff-specific rules

[tool.ruff.lint.pydocstyle]
convention = "google"

# --- Pytest ---
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--strict-markers"

# --- Coverage ---
[tool.coverage.run]
source = ["src"]
branch = true

[tool.coverage.report]
fail_under = 80
show_missing = true

# --- Bandit ---
[tool.bandit]
exclude_dirs = ["tests"]

# --- Commitizen ---
[tool.commitizen]
name = "cz_conventional_commits"
version = "0.1.0"
version_files = ["pyproject.toml:version"]
tag_format = "v$version"
update_changelog_on_bump = true
```

## justfile

Task runner with standard DevOps commands:

```just
# Default recipe
default:
    @just --list

# --- Code quality ---

# Run all checks
check: check-code check-type check-format check-security check-test

# Lint with ruff
check-code:
    ruff check src tests

# Type check
check-type:
    ty check src tests

# Verify formatting
check-format:
    ruff format --check src tests

# Security scan
check-security:
    bandit --recursive --configfile=pyproject.toml src/

# Run tests
check-test:
    pytest --numprocesses=auto tests/

# Run tests with coverage
check-coverage cov_fail_under="80":
    pytest --numprocesses=auto --cov=src --cov-fail-under={{ cov_fail_under }} tests/

# --- Formatting ---

# Run all formatters
format: format-import format-source

# Sort imports
format-import:
    ruff check --select I --fix src tests

# Format source
format-source:
    ruff format src tests

# --- Releases ---

# Bump version and update changelog
release increment="patch":
    cz bump --increment={{ increment }}

# --- Dependencies ---

# Audit dependencies for vulnerabilities
audit:
    pip-audit --desc
```

## Pre-commit Config

`.pre-commit-config.yaml`:

```yaml
default_language_version:
  python: python3.12

repos:
  # --- File format checks (fast, universal) ---
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: "v5.0.0"
    hooks:
      - id: check-added-large-files
      - id: check-case-conflict
      - id: check-merge-conflict
      - id: check-toml
      - id: check-yaml
      - id: debug-statements
      - id: end-of-file-fixer
      - id: mixed-line-ending
      - id: trailing-whitespace

  # --- Project-specific checks (delegate to task runner) ---
  - repo: local
    hooks:
      - id: ruff-check
        name: ruff lint
        entry: ruff check --fix
        language: system
        types: [python]
      - id: ruff-format
        name: ruff format
        entry: ruff format
        language: system
        types: [python]

  # --- Commit message validation ---
  - repo: local
    hooks:
      - id: commitizen
        name: commitizen check
        entry: cz check --commit-msg-file
        language: system
        stages: [commit-msg]
```

Setup for contributors:
```bash
pip install pre-commit
pre-commit install
pre-commit install --hook-type commit-msg
```

## GitHub Actions

### CI Pipeline

`.github/workflows/check.yaml`:

```yaml
name: Check

on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.12", "3.13"]

    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v5

      - name: Set up Python ${{ matrix.python-version }}
        run: uv python install ${{ matrix.python-version }}

      - name: Install dependencies
        run: uv sync --group check

      - name: Lint
        run: uv run ruff check src tests

      - name: Format check
        run: uv run ruff format --check src tests

      - name: Type check
        run: uv run ty check src tests

      - name: Security scan
        run: uv run bandit --recursive --configfile=pyproject.toml src/

      - name: Test with coverage
        run: uv run pytest --numprocesses=auto --cov=src --cov-fail-under=80 tests/
```

### Release Pipeline

`.github/workflows/release.yaml`:

```yaml
name: Release

on:
  push:
    tags: ["v*"]

permissions:
  id-token: write  # PyPI trusted publishing

jobs:
  publish:
    runs-on: ubuntu-latest
    environment: release

    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v5

      - name: Build package
        run: uv build

      - name: Publish to PyPI
        uses: pypa/gh-action-pypi-publish@release/v1
```

### Dependabot

`.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
    labels:
      - "dependencies"

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    labels:
      - "ci"
```

## Dockerfile

Multi-stage build for Python CLI/service:

```dockerfile
# Stage 1: Build
FROM python:3.12-slim AS builder

WORKDIR /build
RUN pip install uv

COPY pyproject.toml uv.lock ./
RUN uv sync --no-dev --frozen

COPY src/ ./src/

# Stage 2: Runtime
FROM python:3.12-slim

RUN useradd -m -u 1000 app
WORKDIR /app

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

COPY --from=builder /build/.venv /app/.venv
COPY --from=builder /build/src ./src/

ENV PATH="/app/.venv/bin:$PATH"
USER app

ENTRYPOINT ["python", "-m", "myproject"]
```

**Size comparison:**
- `python:3.12` — ~1GB
- `python:3.12-slim` — ~150MB (recommended)
- `python:3.12-alpine` — ~50MB (lacks glibc, breaks some packages)

## .editorconfig

Cross-editor consistency:

```ini
root = true

[*]
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
charset = utf-8

[*.py]
indent_style = space
indent_size = 4
max_line_length = 88

[*.{yaml,yml,toml,json}]
indent_style = space
indent_size = 2

[Makefile]
indent_style = tab

[*.md]
trim_trailing_whitespace = false
```

## MkDocs

`mkdocs.yml` for documentation:

```yaml
site_name: My Project
site_description: Project description
repo_url: https://github.com/user/project

theme:
  name: material
  palette:
    scheme: slate
  features:
    - navigation.tabs
    - navigation.top
    - search.suggest

plugins:
  - search
  - mkdocstrings:
      handlers:
        python:
          options:
            docstring_style: google
            show_source: true

nav:
  - Home: index.md
  - Getting Started: getting-started.md
  - API Reference: api/index.md
```

Dependencies to add:
```toml
[dependency-groups]
docs = [
    "mkdocs-material>=9.0",
    "mkdocstrings[python]>=0.24",
]
```
