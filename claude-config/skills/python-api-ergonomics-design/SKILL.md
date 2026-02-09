---
name: python-api-ergonomics-design
description: Python API and SDK design pattern selection, tradeoff analysis, and ergonomics review. Use when designing library APIs, choosing between builder/fluent/decorator patterns, reviewing SDK ergonomics, or when the user asks which API pattern fits their problem.
---

# Python API Ergonomics Design

Help users choose the right API design pattern for their Python library or SDK, with emphasis on tradeoffs, common mistakes, and Python-specific ergonomics.

## Contents

- Decision Framework
- Ergonomics Principles (pattern-independent)
- Pattern Selection Matrix
- Common Mistakes by Pattern
- Anti-Patterns
- Review Checklist

## Decision Framework

Ask these questions to narrow the pattern space. Each answer eliminates options and strengthens recommendations.

### 1. Who are your users?

| User Type | Implications | Lean Toward |
|-----------|-------------|-------------|
| **Data scientists** | Prefer method chaining, notebook-friendly | Fluent, composition |
| **Application developers** | Prefer explicit, typed APIs | Config objects, factories |
| **Platform engineers** | Prefer extensible, pluggable systems | Protocol/ABC, plugins |
| **Beginners / broad audience** | Prefer obvious, flat APIs | Simple functions, config objects |

### 2. What is the call-site frequency?

| Frequency | Implications | Lean Toward |
|-----------|-------------|-------------|
| **Called once** (setup, config) | Verbose is fine, clarity matters | Config objects, builder |
| **Called often** (inner loops, pipelines) | Brevity matters, chaining natural | Fluent, composition |
| **Called by framework** (hooks, handlers) | Convention-driven, discoverable | Decorators, callbacks, protocols |

### 3. What is the configuration complexity?

| Complexity | Pattern |
|-----------|---------|
| **1-3 params** | Simple function arguments |
| **4-8 params** | Config object (Pydantic model) |
| **8+ params** or **conditional params** | Builder pattern |
| **Hierarchical config** | Nested config objects |

### 4. Does the API need to compose?

| Composition Need | Pattern |
|-----------------|---------|
| **Operations chain sequentially** | Fluent interface |
| **Functions transform data in stages** | Functional composition / pipe |
| **Independent operations** | Flat functions (do NOT force chaining) |
| **Mix-and-match capabilities** | Plugins, protocols |

### 5. What resources need lifecycle management?

| Resource Pattern | Approach |
|-----------------|----------|
| **Open/close, connect/disconnect** | Context manager (`with`) |
| **Acquire/release with error recovery** | Context manager + error handling |
| **No lifecycle** | Skip context managers entirely |
| **Async resources** | `async with` + structured concurrency |

### 6. What is the type-checker story?

| Requirement | Implications |
|-------------|-------------|
| **Must pass mypy/pyright strict** | Avoid `__getattr__`, prefer typed config objects, use `Self` return type |
| **Type hints nice-to-have** | More flexibility, protocols work well |
| **Dynamic is fine** | `__getattr__`, metaclasses acceptable |

### 7. Is this wrapping an existing system or creating a new abstraction?

| Situation | Approach |
|-----------|----------|
| **Wrapping external API/service** | Mirror the mental model users already have; thin wrapper |
| **New domain abstraction** | Design the API users wish existed; declarative models |
| **Providing extensibility** | Protocol/ABC for interface; factory for creation |

## Ergonomics Principles

These apply regardless of which pattern you choose. They are the highest-value improvements to any Python API.

### Progressive Disclosure

Simple things should be simple. Complex things should be possible.

```python
# Level 1: One line for the common case
result = client.query("SELECT * FROM users")

# Level 2: Options for power users
result = client.query("SELECT * FROM users", timeout=30, retry=3)

# Level 3: Full control when needed
result = client.query(
    QueryConfig(sql="SELECT * FROM users", timeout=30, retry=3, explain=True)
)
```

### Sensible Defaults

Every parameter should have a default that works for 80% of users. If you cannot pick a default, the parameter likely belongs in a separate "advanced" API.

### Obvious Naming

Names should match the user's mental model, not the implementation.

| Implementation-driven (bad) | User-driven (good) |
|----------------------------|-------------------|
| `execute_query_pipeline` | `query` |
| `initialize_connection_pool` | `connect` |
| `serialize_to_json_string` | `to_json` |
| `get_or_create_singleton` | `instance` |

### Consistent Return Types

A method should always return the same type. Do not return `str` sometimes and `None` other times without making it explicit in the signature (`str | None`).

### Fail Early, Fail Clearly

Validate at construction time, not at use time. Use the context + cause + fix error pattern:

```python
raise APIError(
    context="Connecting to database 'analytics'",
    cause="Connection refused on port 5432",
    fix="Verify the database is running: `pg_isready -p 5432`"
)
```

### Minimize Surprise

If a method name suggests it reads data, it should not modify state. If a builder method returns `self`, ALL builder methods should return `self`. Consistency beats cleverness.

## Pattern Selection Matrix

Quick reference. Claude already knows how to implement each pattern - this table helps choose.

| Pattern | Best For | Avoid When | Type Safety | Testability |
|---------|----------|------------|-------------|-------------|
| **Fluent interface** | Query builders, DSLs, pipelines | Independent operations; side effects per step | Good (`-> Self`) | Medium (hard to test mid-chain) |
| **Builder** | Complex object construction (8+ params) | Simple objects (use kwargs) | Excellent | Excellent |
| **Factory** | Creating varied types from config | Single known type | Excellent | Excellent |
| **Config objects** | API parameters, validated settings | Trivial 1-2 param functions | Excellent (Pydantic) | Excellent |
| **Context managers** | Resource lifecycle (files, connections, locks) | No cleanup needed | Good | Excellent |
| **Decorators** | Cross-cutting concerns (auth, logging, CLI) | Core business logic; many params on decorator | Medium | Medium (test unwrapped fn) |
| **Descriptors** | Computed properties, validated assignment | Simple attributes; too many on one class | Excellent | Excellent |
| **Protocol/ABC** | Extension points, plugin interfaces | Single implementation; YAGNI | Excellent | Excellent (easy to mock) |
| **Callbacks** | Events, async completion, hooks | Sequential workflows; complex dependencies | Medium (`Callable`) | Medium |
| **Composition** | Data pipelines, transform chains | Stateful operations | Good | Excellent (pure functions) |
| **Plugins** | Third-party extensibility | Core features; simple apps | Good | Excellent |

### When Patterns Combine

Real APIs often combine 2-3 patterns. Common combinations:

| Combination | Example |
|-------------|---------|
| Config object + factory | Pydantic model selects backend via discriminated union |
| Fluent + context manager | `with db.connect() as conn: conn.query(...).filter(...).all()` |
| Decorator + protocol | FastAPI routes with dependency injection |
| Builder + validation | Construct complex object, validate on `.build()` |
| Protocol + factory | ABC defines interface, factory creates implementations |

## Common Mistakes by Pattern

These are the judgments Claude should make that go beyond pattern knowledge.

### Fluent Interface Mistakes

**Forcing fluent on independent operations.** If methods don't logically chain, don't return `self`. The test: does reading the chain left-to-right tell a coherent story?

```python
# BAD - these operations are independent, chaining adds nothing
user.set_name("Alice").set_email("a@b.com").save().notify()

# GOOD - these operations form a logical pipeline
query.select("name", "age").where(age > 18).order_by("name").limit(10)
```

**Side effects in the middle of a chain.** If `.save()` writes to disk but `.notify()` might fail, the user cannot easily handle the error. Fluent chains should be either all-building or have one terminal operation.

**Missing `-> Self` type hint.** Without it, IDE autocomplete breaks after the first chained call. Use `typing.Self` (3.11+) or `TypeVar` bound to the class.

### Builder Mistakes

**Using a builder when kwargs suffice.** If the object has < 5 parameters and no conditional logic, a Pydantic model with keyword arguments is simpler and more Pythonic.

**Forgetting to validate on `.build()`**. The whole point of a builder is deferred validation. If `.build()` doesn't validate, you have a verbose constructor with extra steps.

### Decorator Mistakes

**Too many parameters on the decorator itself.** If your decorator takes 5+ arguments, it is a configuration problem disguised as a decorator. Use a config object instead.

```python
# BAD - decorator doing too much
@route("/users", methods=["GET"], auth="jwt", cache=300, rate_limit=100, cors=True)
def get_users(): ...

# GOOD - separate concerns
@route("/users")
@require_auth("jwt")
@cache(ttl=300)
def get_users(): ...
```

**Not preserving function metadata.** Always use `@functools.wraps`. Without it, `help()`, `__name__`, and `__doc__` break.

### Context Manager Mistakes

**Suppressing exceptions silently.** Returning `True` from `__exit__` swallows errors. Almost never what you want.

**Using context managers for non-resource concerns.** If there is nothing to clean up, a context manager adds ceremony without value.

### Protocol/ABC Mistakes

**Creating an abstraction for one implementation.** If you have `BaseStore` and only `DuckDBStore`, the abstraction is premature. Wait for the second implementation.

**Using ABC when Protocol would suffice.** ABCs require explicit inheritance. Protocols use structural typing - any object with matching methods qualifies. Prefer Protocol unless you need `__init_subclass__` hooks or want to force explicit opt-in.

### Config Object Mistakes

**Making everything configurable.** 90% of users want the default. Expose only what users actually vary. Move the rest to internal constants.

**Flat config for hierarchical concerns.** If config has logical groups (`database.host`, `database.port`, `cache.ttl`), nest the models instead of flattening to `database_host`, `database_port`.

### `__getattr__` Mistakes

**Sacrificing IDE support for magic.** Dynamic attribute resolution kills autocomplete, type checking, and discoverability. Only use when the API surface is genuinely dynamic (e.g., wrapping an unknown external schema).

## Anti-Patterns

| Anti-Pattern | Why It Fails | Instead |
|-------------|-------------|---------|
| **Pattern tourism** | Using a pattern because it's interesting, not because it fits | Start from the decision framework |
| **Premature abstraction** | `BaseX` with one `ConcreteX` | Wait for the second implementation |
| **God config** | One config object with 30+ fields | Split into logical groups |
| **Stringly typed** | `mode="fast"` instead of `Mode.FAST` | Use enums or Literal types |
| **Leaky abstraction** | Wrapper that requires knowing the wrapped library | Provide complete mental model |
| **Inconsistent returns** | Some methods return `self`, others return `None` | Pick one pattern per API layer |
| **Documentation-driven API** | API only makes sense after reading docs | Redesign for discoverability |
| **Over-engineering for extensibility** | Plugin system for 3 internal modules | Direct imports; add plugins when external users exist |

## Review Checklist

When reviewing an existing Python API or SDK design:

### Discoverability
- [ ] Can a user guess the method name without reading docs?
- [ ] Does IDE autocomplete show the right methods at each step?
- [ ] Are related operations grouped (by module, class, or namespace)?

### Simplicity
- [ ] Does the common case take 1-3 lines?
- [ ] Are there sensible defaults for every parameter?
- [ ] Can a beginner use the API without understanding the internals?

### Type Safety
- [ ] Do all public methods have type hints?
- [ ] Do fluent methods return `Self` (not untyped `self`)?
- [ ] Are union types explicit (`str | None`, not implicit `None` returns)?
- [ ] Does the API work with mypy/pyright without `# type: ignore`?

### Error Handling
- [ ] Are errors raised at construction time, not use time?
- [ ] Do error messages include context, cause, and fix?
- [ ] Are invalid states unrepresentable (via types, not runtime checks)?

### Consistency
- [ ] Do similar operations have similar signatures?
- [ ] Is naming consistent (not `get_user` + `fetch_account` + `load_profile`)?
- [ ] Are return types predictable (same method always returns same type)?

### Python Idiom
- [ ] Does it follow the Zen of Python? ("Simple is better than complex")
- [ ] Does it use Python idioms? (`with` for resources, `@property` for computed attrs)
- [ ] Does it avoid Java-isms? (No `getUserName()` when `.user_name` works)

For detailed code examples of each pattern, see [reference.md](reference.md).
