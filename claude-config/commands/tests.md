---
name: tests
description: "Generate, update, or run tests"
argument-hint: '[generate <file>|update|coverage|run [pattern]]'
---

/cw:tests $ARGUMENTS

Generate or run tests.

## Usage

```
/cw:tests                       # Auto-detect what needs tests
/cw:tests generate <file>       # Generate tests for source file
/cw:tests update                # Update tests for recent code changes
/cw:tests coverage              # Find and fill coverage gaps
/cw:tests run [pattern]         # Run tests with optional filter
```

## Skills to Load

- **designing-tests**: Test strategy, TDD/BDD approaches, mocking patterns

## Modes

### Auto (default)

1. Check `git diff` for changed source files
2. Identify files without corresponding tests
3. Suggest test generation or updates

### Generate

Generate tests for a specific source file:

```bash
/cw:tests generate core         # tests/test_core.py
/cw:tests generate store        # tests/test_store.py
```

**Workflow:**
1. Read source file to understand what to test
2. Read existing tests for patterns
3. Read test fixtures/conftest for available helpers
4. Write tests following project conventions
5. Run test suite to verify

### Update

Update existing tests to reflect code changes:

1. Identify changed source files: `git diff --name-only -- src/`
2. Map to test files
3. Update tests to match new code
4. Verify tests pass

| Code Change | Test Action |
|-------------|-------------|
| New function | Add new tests |
| Changed signature | Update test calls |
| Changed behavior | Update assertions |
| Deleted code | Remove tests |

### Coverage

Find and fill coverage gaps:

1. Run coverage report
2. Identify uncovered lines, branches, edge cases
3. Prioritize by impact (core functionality first)
4. Generate tests for highest-impact gaps
5. Re-run coverage to verify improvement

### Run

Run tests with optional filter:

```bash
/cw:tests run                   # All tests
/cw:tests run core              # tests/test_core.py
/cw:tests run "pattern"         # Pattern match: -k "pattern"
```

## Test Structure

Follow these conventions:
- Mirror source structure: `src/module.py` -> `tests/test_module.py`
- Use Given-When-Then comments
- Naming: `test_<function>_<scenario>_<expected_result>`
- One behavior per test
- Independent tests (run in any order)

## Test Format Example

```python
def test_function_raises_when_input_invalid():
    # Given an invalid input
    invalid_input = ""

    # When/Then calling function should raise
    with pytest.raises(ValueError, match="cannot be empty"):
        function(invalid_input)
```
