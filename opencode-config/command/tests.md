---
description: Generate, update, or run tests
---

Generate or run tests for mlforge code.

Arguments: $ARGUMENTS

## Usage

```
/tests                       # Auto-detect what needs tests
/tests generate <file>       # Generate tests for source file
/tests update                # Update tests for recent code changes
/tests coverage              # Find and fill coverage gaps
/tests run [pattern]         # Run tests with optional filter
```

## Skills to Load

- **designing-tests**: Test strategy, TDD/BDD approaches, mocking, and mlforge patterns

## Modes

### Auto (default)

1. Check `git diff` for changed source files
2. Identify files without corresponding tests
3. Suggest test generation or updates

### Generate

Generate tests for a specific source file:

```bash
/tests generate core         # tests/test_core.py
/tests generate store        # tests/test_store.py
```

**Workflow:**
1. Read source file to understand what to test
2. Read existing tests for patterns
3. Read `tests/conftest.py` for available fixtures
4. Write tests following `designing-tests` skill
5. Run: `uv run just check-test`

### Update

Update existing tests to reflect code changes:

1. Identify changed source files: `git diff --name-only -- src/`
2. Map to test files: `src/mlforge/core.py` -> `tests/test_core.py`
3. Update tests to match new code
4. Verify: `uv run just check-test`

| Code Change | Test Action |
|-------------|-------------|
| New function | Add new tests |
| Changed signature | Update test calls |
| Changed behavior | Update assertions |
| Deleted code | Remove tests |

### Coverage

Find and fill coverage gaps:

```bash
uv run pytest tests/ --cov=src/mlforge --cov-report=term-missing
```

Target: **80% minimum** coverage.

### Run

Run tests with optional filter:

```bash
/tests run                   # All tests
/tests run core              # tests/test_core.py
/tests run "versioning"      # Pattern match: -k "versioning"
```

## Commands Reference

```bash
uv run just check-test          # Run all tests
uv run just check-coverage      # With 80% minimum
uv run pytest tests/test_core.py -v              # Specific file
uv run pytest tests/ -k "versioning" -v          # Pattern match
```
