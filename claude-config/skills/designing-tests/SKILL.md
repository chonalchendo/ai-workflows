---
name: designing-tests
description: Testing strategies and patterns including TDD, BDD, test pyramid, mocking, and coverage strategies. Use when planning test coverage, choosing testing approaches, designing test suites, or debugging flaky tests.
---

# Designing Tests

Strategies and patterns for designing effective, maintainable test suites.

## The Testing Pyramid

```
                 ┌─────────┐
                 │   E2E   │  ← Few, slow, expensive
                 │  Tests  │     (Selenium, Playwright)
                 ├─────────┤
                 │         │
              ┌──┤ Integr- │  ← Some, medium speed
              │  │  ation  │     (API tests, DB tests)
              │  │  Tests  │
              │  ├─────────┤
              │  │         │
              │  │  Unit   │  ← Many, fast, cheap
              │  │  Tests  │     (Pure functions, isolated)
              └──┴─────────┘
```

| Level       | Speed | Scope                 | Quantity      | Purpose               |
| ----------- | ----- | --------------------- | ------------- | --------------------- |
| Unit        | ~ms   | Single function/class | Many (70-80%) | Logic correctness     |
| Integration | ~s    | Multiple components   | Some (15-20%) | Component interaction |
| E2E         | ~10s+ | Full system           | Few (5-10%)   | User flows work       |

## Test-Driven Development (TDD)

### The Red-Green-Refactor Cycle

```
     ┌─────────────────────────────────┐
     │                                 │
     ▼                                 │
┌─────────┐    ┌─────────┐    ┌────────┴──┐
│   RED   │───▶│  GREEN  │───▶│ REFACTOR  │
│  Write  │    │  Make   │    │  Clean    │
│ failing │    │   it    │    │   up      │
│  test   │    │  pass   │    │  code     │
└─────────┘    └─────────┘    └───────────┘
```

### TDD Best Practices

1. **Write the test first** - Don't write production code without a failing test
2. **Write the minimal test** - One behavior per test
3. **Write the minimal code** - Just enough to pass
4. **Refactor ruthlessly** - Clean up after green
5. **Run tests frequently** - After every small change

## Test Design Patterns

### Arrange-Act-Assert (AAA)

```python
def test_user_registration():
    # Arrange - Set up preconditions
    user_data = {"email": "test@example.com", "password": "secure123"}
    user_service = UserService(mock_repository)

    # Act - Perform the action
    result = user_service.register(user_data)

    # Assert - Verify the outcome
    assert result.success is True
    assert result.user.email == "test@example.com"
```

### Given-When-Then (BDD style)

```python
def test_order_cancellation():
    # Given - a confirmed order
    order = create_confirmed_order()

    # When - the customer cancels it
    order.cancel()

    # Then - the order is cancelled and refund initiated
    assert order.status == "cancelled"
    assert order.refund_initiated is True
```

### Test Data Builders

```python
class UserBuilder:
    def __init__(self):
        self.email = "default@test.com"
        self.name = "Test User"
        self.role = "user"

    def with_email(self, email):
        self.email = email
        return self

    def with_role(self, role):
        self.role = role
        return self

    def build(self):
        return User(email=self.email, name=self.name, role=self.role)

# Usage
admin = UserBuilder().with_role("admin").build()
```

## Mocking Strategies

### When to Mock

| Mock                      | Don't Mock                       |
| ------------------------- | -------------------------------- |
| External APIs             | Pure business logic              |
| Database (for unit tests) | Simple value objects             |
| File system               | Deterministic functions          |
| Time/random               | Core domain entities             |
| Third-party services      | Internal collaborators (usually) |

### Mock Types

| Type     | Purpose                   | Example                          |
| -------- | ------------------------- | -------------------------------- |
| **Stub** | Return canned responses   | `mock.return_value = 42`         |
| **Mock** | Verify interactions       | `mock.assert_called_with(...)`   |
| **Spy**  | Track real calls          | Wraps real object, records calls |
| **Fake** | Simplified implementation | In-memory database               |

## Test Coverage Strategy

### What to Cover

| Priority | What               | Why                     |
| -------- | ------------------ | ----------------------- |
| High     | Business logic     | Core value              |
| High     | Edge cases         | Where bugs hide         |
| High     | Error paths        | Graceful failures       |
| Medium   | Integration points | Contract validation     |
| Low      | UI layout          | Brittle, low value      |
| Low      | Third-party code   | Not your responsibility |

### Coverage Metrics

| Metric          | Target | Notes                 |
| --------------- | ------ | --------------------- |
| Line coverage   | 70-80% | Basic minimum         |
| Branch coverage | 60-70% | Catches conditionals  |
| Mutation score  | 50-70% | Measures test quality |

### Meaningful Coverage

```
HIGH VALUE:
  ✓ Core business logic
  ✓ Data transformations
  ✓ Error handling
  ✓ Security-sensitive code

LOW VALUE:
  ✗ Getters/setters
  ✗ Constructor-only classes
  ✗ Framework boilerplate
  ✗ Configuration files
```

## Handling Flaky Tests

### Common Causes

| Cause                 | Solution                      |
| --------------------- | ----------------------------- |
| Timing issues         | Use explicit waits, not sleep |
| Shared state          | Isolate test data             |
| External dependencies | Mock or use containers        |
| Race conditions       | Add synchronization           |
| Date/time             | Mock time providers           |
| Random data           | Seed random generators        |

### Flaky Test Checklist

- [ ] Is the test relying on timing?
- [ ] Is there shared state between tests?
- [ ] Is there an external dependency?
- [ ] Is the order of execution assumed?
- [ ] Is there non-deterministic data?

## Test Organization

### File Structure

```
tests/
├── unit/                    # Unit tests
│   ├── services/
│   │   └── test_user_service.py
│   └── models/
│       └── test_order.py
├── integration/             # Integration tests
│   ├── api/
│   │   └── test_user_endpoints.py
│   └── repositories/
│       └── test_user_repository.py
├── e2e/                     # End-to-end tests
│   └── test_checkout_flow.py
├── fixtures/                # Shared fixtures
│   └── factories.py
└── conftest.py              # Pytest configuration
```

### Naming Conventions

```python
# Pattern: test_[what]_[condition]_[expected]

def test_calculate_total_with_discount_returns_reduced_price():
    pass

def test_login_with_invalid_password_raises_auth_error():
    pass

def test_order_when_cancelled_sends_refund_notification():
    pass
```

## Anti-Patterns to Avoid

1. **Testing implementation, not behavior** - Tests break on refactor
2. **Large test methods** - Hard to debug, unclear intent
3. **Excessive mocking** - Tests don't reflect reality
4. **Shared mutable state** - Tests affect each other
5. **Ignoring test failures** - Broken windows effect
6. **Testing private methods** - Coupling to implementation
7. **No assertion** - Tests that can't fail
8. **Copy-paste tests** - Maintenance nightmare
