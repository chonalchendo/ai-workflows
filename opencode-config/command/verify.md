---
description: Multi-phase verification pipeline - lint, type, test, review
---

# /verify - Verification Pipeline

Comprehensive verification of changes using progressive quality gates. Run cheap checks first, expensive checks later. Stop on first failure.

Arguments: $ARGUMENTS

## Usage

```
/verify                    # Verify all recent changes
/verify quick              # Just lint + type check
/verify full               # All checks including code review
/verify <file>             # Verify specific file/module
```

## Verification Pipeline

### Phase 1: Fast Checks (Fail-Fast Gate)

Run these quick checks first (~5-30 seconds each). Stop on first failure:

```bash
# 1. Lint Check
uv run just check-code

# 2. Type Check  
uv run just check-type

# 3. Format Check
uv run just check-format
```

**If any fail**: Stop and report. Fix issues before proceeding.

### Phase 2: Security Check

```bash
# Security scan
uv run just check-security
```

### Phase 3: Test Execution

```bash
# Run tests with coverage
uv run just check-test

# Or with coverage enforcement
uv run just check-coverage
```

**Report**: Test results, coverage percentage, any failures.

### Phase 4: Code Review (Optional - for `full` mode)

Spawn @code-reviewer for adversarial review:
- Logic errors and edge cases
- Consistency with codebase patterns
- Test coverage gaps

## Output Format

```
Verification Report
===================

Fast Checks (Phase 1):
  [x] Lint:   PASS
  [x] Type:   PASS
  [x] Format: PASS

Security (Phase 2):
  [x] Bandit: PASS (0 issues)

Tests (Phase 3):
  [x] Tests:    42 passed, 0 failed
  [x] Coverage: 85% (minimum: 80%)

Code Review (Phase 4):
  [x] No critical issues found

Overall: READY TO COMMIT
```

## Failure Output

```
Verification Report
===================

Fast Checks (Phase 1):
  [x] Lint:   PASS
  [ ] Type:   FAIL

STOPPED at Phase 1 - Type Check Failed

Error:
  src/mlforge/core.py:42: error: Argument 1 to "write" has incompatible type...

Fix the type error and run /verify again.
```

## Quick Mode (`/verify quick`)

Only runs Phase 1:
- Lint check
- Type check
- Format check

Useful for rapid iteration before full verification.

## Full Mode (`/verify full`)

Runs all phases including:
- Phase 1-3 checks
- Phase 4 code review via @code-reviewer

## mlforge-Specific Commands

| Check | Command |
|-------|---------|
| All checks | `uv run just check` |
| Lint only | `uv run just check-code` |
| Type only | `uv run just check-type` |
| Format only | `uv run just check-format` |
| Security | `uv run just check-security` |
| Tests | `uv run just check-test` |
| Coverage | `uv run just check-coverage` |
