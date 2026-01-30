---
name: verify
description: "Multi-phase verification pipeline - lint, type, test, review"
argument-hint: '[quick|full|<file>]'
---

/cw:verify $ARGUMENTS

Comprehensive verification of changes using progressive quality gates. Run cheap checks first, expensive checks later. Stop on first failure.

## Usage

```
/cw:verify                    # Verify all recent changes
/cw:verify quick              # Just lint + type check
/cw:verify full               # All checks including code review
/cw:verify <file>             # Verify specific file/module
```

## Verification Pipeline

### Phase 1: Fast Checks (Fail-Fast Gate)

Run these quick checks first. Stop on first failure:

1. **Lint Check** - Code style and errors
2. **Type Check** - Static type analysis
3. **Format Check** - Code formatting

**If any fail**: Stop and report. Fix issues before proceeding.

### Phase 2: Security Check

Run security scanning tools (e.g., bandit, semgrep).

### Phase 3: Test Execution

Run tests with coverage enforcement.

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
  [x] Security scan: PASS (0 issues)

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
  src/module.py:42: error: Argument 1 to "write" has incompatible type...

Fix the type error and run /cw:verify again.
```

## Quick Mode (`/cw:verify quick`)

Only runs Phase 1:
- Lint check
- Type check
- Format check

Useful for rapid iteration before full verification.

## Full Mode (`/cw:verify full`)

Runs all phases including:
- Phase 1-3 checks
- Phase 4 code review via @code-reviewer
