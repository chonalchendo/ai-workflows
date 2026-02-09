---
name: devops
description: DevOps audit and tooling recommendations for Python projects. Use when setting up a new project, auditing an existing project for DevOps gaps, adding CI/CD, configuring pre-commit hooks, automating releases, or improving development workflow automation.
---

# DevOps for Python Projects

Audit projects for DevOps maturity and recommend tooling grounded in what DevOps actually solves.

## Why DevOps Exists

Every DevOps practice traces back to one fundamental problem: **code changes introduce risk.** DevOps minimizes the cost and probability of that risk reaching users.

Six goals, in priority order:

| # | Goal | What it prevents | Feedback speed |
|---|------|-----------------|----------------|
| 1 | **Correctness** | Broken behavior reaching users | Seconds (tests) |
| 2 | **Consistency** | "Works on my machine" drift | Seconds (linting/formatting) |
| 3 | **Safety** | Vulnerabilities, secrets exposure | Minutes (scanning) |
| 4 | **Reproducibility** | Non-deterministic builds/deploys | Minutes (lock files, containers) |
| 5 | **Velocity** | Manual toil slowing delivery | Minutes (automation) |
| 6 | **Confidence** | Fear of changing code | Ongoing (coverage, fast feedback) |

**When recommending tools, always tie back to which goal they serve.** Don't recommend tooling without explaining the problem it solves.

## Python Tool Map

Opinionated picks for modern Python (3.10+). Each tool maps to a DevOps goal.

### Correctness

| Tool | Purpose | Why this one |
|------|---------|-------------|
| **pytest** | Test framework | Fixture system, plugin ecosystem, assertion introspection |
| **pytest-cov** | Coverage enforcement | Threshold gates prevent coverage regression |
| **pytest-xdist** | Parallel test execution | Fast feedback on large test suites |
| **pytest-mock** | Mocking | Clean `mocker` fixture, less boilerplate than `unittest.mock` |

### Consistency

| Tool | Purpose | Why this one |
|------|---------|-------------|
| **ruff** | Linting + formatting | 10-100x faster than flake8+black, single tool for both |
| **ty** / **mypy** / **pyright** | Type checking | Catches ~30% of bugs statically; ty is fastest |
| **pre-commit** | Git hook framework | Enforces standards before code reaches CI |
| **commitizen** | Commit message format | Conventional commits enable automated changelogs |

### Safety

| Tool | Purpose | Why this one |
|------|---------|-------------|
| **bandit** | Code security scanning | Finds hardcoded secrets, insecure crypto, injection risks |
| **pip-audit** | Dependency vulnerability scan | Checks installed packages against known CVEs |
| **Dependabot** / **Renovate** | Automated dependency updates | Prevents stale dependencies accumulating vulnerabilities |

### Reproducibility

| Tool | Purpose | Why this one |
|------|---------|-------------|
| **uv** | Package manager + resolver | Fast, deterministic, generates lock files |
| **pyproject.toml** | Project metadata | PEP 518/621 standard, single source of truth |
| **uv.lock** / **constraints.txt** | Dependency pinning | Exact versions for reproducible installs |
| **Docker** (multi-stage) | Containerization | Isolate runtime from build dependencies |

### Velocity

| Tool | Purpose | Why this one |
|------|---------|-------------|
| **just** / **make** | Task runner | Standardize commands across contributors |
| **GitHub Actions** | CI/CD | Native GitHub integration, matrix testing, caching |
| **commitizen bump** | Release automation | Version bump + changelog + tag in one command |

### Confidence

| Tool | Purpose | Why this one |
|------|---------|-------------|
| **Coverage thresholds** | Prevent regression | `--cov-fail-under=80` as CI gate |
| **Matrix testing** | Version compatibility | Test across Python versions you support |
| **Branch protection** | Require passing CI | Prevent merging broken code |

## Maturity Model

**Don't dump everything on a new project.** Scale tooling to project maturity.

### Essential (Day 1)

Every project, no exceptions:

- [ ] `pyproject.toml` with build system and dependencies
- [ ] `ruff` for linting + formatting (single config in pyproject.toml)
- [ ] `pytest` with at least smoke tests
- [ ] `.gitignore` covering Python artifacts
- [ ] Task runner (`just` or `Makefile`) with `check`, `test`, `format` commands

### Recommended (Before first collaborator)

Before anyone else touches the code:

- [ ] Type checker (`ty`, `mypy`, or `pyright`) in CI
- [ ] Coverage threshold enforced (`--cov-fail-under=80`)
- [ ] Pre-commit hooks (file checks + linting + formatting)
- [ ] CI pipeline running all checks on PRs
- [ ] Lock file committed (`uv.lock`)
- [ ] `bandit` security scanning

### Advanced (Before production / public release)

When the project has users or runs in production:

- [ ] Conventional commits enforced (commitizen)
- [ ] Automated changelog generation
- [ ] Release automation (version bump + tag + publish)
- [ ] Dependency update automation (Dependabot/Renovate)
- [ ] `pip-audit` in CI pipeline
- [ ] Docker multi-stage build (if deployed as service)
- [ ] Branch protection rules on main
- [ ] Matrix testing across supported Python versions
- [ ] API documentation auto-generation (MkDocs + mkdocstrings)

## Project Audit

When auditing a project, check these in order. Report only **gaps** — don't list what's already in place unless asked.

### Step 1: Read project files

Check for existence and content of:
- `pyproject.toml` — build system, dependencies, tool config
- `justfile` / `Makefile` — task automation
- `.pre-commit-config.yaml` — git hooks
- `.github/workflows/` — CI/CD pipelines
- `.github/dependabot.yml` — dependency automation
- `Dockerfile` — containerization
- `constraints.txt` / `uv.lock` — dependency pinning

### Step 2: Evaluate against maturity tier

Determine the project's stage:
- **Solo/early**: Essential tier
- **Team/shared**: Recommended tier
- **Production/public**: Advanced tier

### Step 3: Report gaps

For each gap found:
1. **What's missing** — the specific tool or config
2. **Which goal it serves** — correctness, consistency, safety, etc.
3. **Risk of not having it** — what can go wrong
4. **How to add it** — concrete steps or config (reference `reference.md`)

### Step 4: Prioritize

Order recommendations by:
1. Risk (safety > correctness > consistency)
2. Effort (quick wins first)
3. Maturity tier (don't suggest Advanced items for an Essential-tier project)

## Anti-Patterns

| Anti-Pattern | Why it's harmful | Instead |
|-------------|-----------------|---------|
| **Tool maximalism** | 20 tools on a weekend project creates maintenance burden | Match tooling to maturity tier |
| **Slow pre-commit hooks** | Hooks >10s actively harm velocity (developers skip them) | Keep hooks fast; run heavy checks in CI only |
| **Multiple formatters** | ruff + black conflict and waste time | Pick one (ruff) |
| **Tight version pinning in libraries** | `==1.2.3` breaks downstream compatibility | Use `>=1.2.3` for libraries, pin in apps |
| **Coverage theater** | 100% coverage with meaningless assertions | Focus on behavior coverage, not line coverage |
| **CI-only quality** | No local checks means slow feedback loops | Pre-commit for fast checks, CI for thorough ones |
| **Ignoring too many lint rules** | Undermines the point of linting | Fix the code, don't suppress the warnings |
| **No lock files** | "It worked yesterday" failures | Commit `uv.lock` for apps; optional for libraries |
| **Skipping type checking** | Misses bugs that tests won't catch | Add gradually; start with `--warn-return-type` |
| **Manual releases** | Error-prone, unrepeatable | `commitizen bump` or equivalent automation |

## Config Locations

Standard locations for Python DevOps config:

| Config | Location | Notes |
|--------|----------|-------|
| Build system | `pyproject.toml` `[build-system]` | PEP 518 |
| Dependencies | `pyproject.toml` `[project.dependencies]` | PEP 621 |
| Dev dependencies | `pyproject.toml` `[dependency-groups]` | PEP 735 |
| ruff | `pyproject.toml` `[tool.ruff]` | Lint + format config |
| pytest | `pyproject.toml` `[tool.pytest]` | Test config |
| coverage | `pyproject.toml` `[tool.coverage]` | Coverage config |
| commitizen | `pyproject.toml` `[tool.commitizen]` | Commit/version config |
| bandit | `pyproject.toml` `[tool.bandit]` | Security scan config |
| Pre-commit | `.pre-commit-config.yaml` | Git hooks |
| CI/CD | `.github/workflows/*.yaml` | GitHub Actions |
| Dependabot | `.github/dependabot.yml` | Dependency updates |
| Task runner | `justfile` or `Makefile` | Task automation |
| Docker | `Dockerfile` | Container build |
| Editor | `.editorconfig` | Cross-editor consistency |

See `reference.md` for concrete config snippets.
