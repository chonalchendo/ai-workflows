# Python API Pattern Reference

Concise implementation examples for each pattern. Load when users need "how to implement" guidance beyond "which pattern to choose."

## Fluent Interface

```python
from typing import Self

class QueryBuilder:
    def __init__(self, table: str) -> None:
        self._table = table
        self._conditions: list[str] = []
        self._order: str | None = None
        self._limit: int | None = None

    def where(self, condition: str) -> Self:
        self._conditions.append(condition)
        return self

    def order_by(self, column: str) -> Self:
        self._order = column
        return self

    def limit(self, n: int) -> Self:
        self._limit = n
        return self

    def build(self) -> str:
        """Terminal operation - returns result, not self."""
        sql = f"SELECT * FROM {self._table}"
        if self._conditions:
            sql += " WHERE " + " AND ".join(self._conditions)
        if self._order:
            sql += f" ORDER BY {self._order}"
        if self._limit:
            sql += f" LIMIT {self._limit}"
        return sql

# Usage
query = (QueryBuilder("users")
    .where("age > 18")
    .where("active = true")
    .order_by("created_at")
    .limit(10)
    .build())
```

**Key implementation details:**
- Return `Self` (Python 3.11+) for IDE autocomplete on subclasses
- Pre-3.11: Use `TypeVar('T', bound='QueryBuilder')` with `self: T -> T`
- One terminal method (`.build()`, `.execute()`, `.all()`) returns the result
- Intermediate methods return `self`, terminal method returns the product

**Real-world models:** SQLAlchemy select(), Django QuerySet, Pandas DataFrame

## Builder (Separate Class)

```python
from typing import Self
import pydantic as pdt

class ServerConfig(pdt.BaseModel, frozen=True):
    """Immutable config - built via builder, used everywhere else."""
    host: str
    port: int
    workers: int
    ssl: bool
    timeout: int

class ServerConfigBuilder:
    def __init__(self) -> None:
        self._host: str | None = None
        self._port: int = 8080
        self._workers: int = 4
        self._ssl: bool = False
        self._timeout: int = 30

    def host(self, value: str) -> Self:
        self._host = value
        return self

    def port(self, value: int) -> Self:
        self._port = value
        return self

    def workers(self, value: int) -> Self:
        self._workers = value
        return self

    def ssl(self, enabled: bool = True) -> Self:
        self._ssl = enabled
        return self

    def timeout(self, seconds: int) -> Self:
        self._timeout = seconds
        return self

    def build(self) -> ServerConfig:
        if not self._host:
            raise ValueError("host is required")
        return ServerConfig(
            host=self._host,
            port=self._port,
            workers=self._workers,
            ssl=self._ssl,
            timeout=self._timeout,
        )

# Usage
config = (ServerConfigBuilder()
    .host("0.0.0.0")
    .port(443)
    .ssl()
    .workers(8)
    .build())
```

**When builder beats Pydantic kwargs:** Conditional defaults (e.g., `ssl=True` implies `port=443`), staged construction across multiple call sites, complex validation that depends on multiple field combinations.

**When Pydantic kwargs beat builder:** Most of the time. Python's keyword arguments + Pydantic validation cover 90% of construction needs.

## Factory (Discriminated Union)

```python
from typing import Literal, Union
import pydantic as pdt

class DuckDBConfig(pdt.BaseModel, frozen=True):
    kind: Literal["duckdb"] = "duckdb"
    path: str = ":memory:"

class PostgresConfig(pdt.BaseModel, frozen=True):
    kind: Literal["postgres"] = "postgres"
    host: str
    port: int = 5432

BackendConfig = Union[DuckDBConfig, PostgresConfig]

def create_backend(config: BackendConfig) -> BaseBackend:
    """Factory function driven by discriminated union."""
    match config.kind:
        case "duckdb":
            return DuckDBBackend(config.path)
        case "postgres":
            return PostgresBackend(config.host, config.port)
```

**Python-idiomatic factories:** Use `Literal` discriminator + `match` (3.10+). Avoids the Java-style `AbstractFactory` hierarchy.

## Config Objects

```python
import pydantic as pdt

class RetryConfig(pdt.BaseModel, frozen=True):
    max_attempts: int = pdt.Field(default=3, ge=1, le=10)
    backoff_factor: float = pdt.Field(default=0.5, gt=0)
    retry_on: tuple[type[Exception], ...] = (TimeoutError, ConnectionError)

class ClientConfig(pdt.BaseModel, frozen=True):
    base_url: str
    timeout: int = 30
    retry: RetryConfig = RetryConfig()  # nested config with defaults

# User only specifies what they want to change
client = Client(ClientConfig(base_url="https://api.example.com"))

# Power user overrides nested config
client = Client(ClientConfig(
    base_url="https://api.example.com",
    retry=RetryConfig(max_attempts=5, backoff_factor=1.0),
))
```

**Key principle:** Hierarchical config objects with sensible defaults enable progressive disclosure. Common case is one line; full control is still available.

## Context Managers

```python
from contextlib import contextmanager

# Class-based (when you need instance state)
class Transaction:
    def __init__(self, conn):
        self.conn = conn

    def __enter__(self):
        self.conn.begin()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            self.conn.commit()
        else:
            self.conn.rollback()
        return False  # Never suppress exceptions

# Generator-based (simpler for stateless cases)
@contextmanager
def temporary_directory():
    import tempfile, shutil
    path = tempfile.mkdtemp()
    try:
        yield path
    finally:
        shutil.rmtree(path)

# Async context manager
class AsyncPool:
    async def __aenter__(self):
        self.pool = await create_pool()
        return self.pool

    async def __aexit__(self, *exc):
        await self.pool.close()
        return False
```

## Decorator APIs

```python
import functools
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")

# Simple decorator (no arguments)
def log_calls(func: Callable[P, R]) -> Callable[P, R]:
    @functools.wraps(func)  # Always preserve metadata
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

# Decorator with arguments
def retry(max_attempts: int = 3):
    def decorator(func: Callable[P, R]) -> Callable[P, R]:
        @functools.wraps(func)
        def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception:
                    if attempt == max_attempts - 1:
                        raise
            raise RuntimeError("unreachable")
        return wrapper
    return decorator

@retry(max_attempts=5)
def fetch_data(url: str) -> dict: ...
```

**Type-safe decorators:** Use `ParamSpec` + `TypeVar` (Python 3.10+) to preserve the decorated function's signature for IDE autocomplete and type checkers.

## Protocol vs ABC

```python
from typing import Protocol, runtime_checkable
from abc import ABC, abstractmethod

# Protocol - structural typing (duck typing with type hints)
@runtime_checkable
class Serializable(Protocol):
    def to_dict(self) -> dict: ...
    def to_json(self) -> str: ...

# Any class with matching methods works - no inheritance needed
class User:
    def to_dict(self) -> dict:
        return {"name": self.name}
    def to_json(self) -> str:
        return json.dumps(self.to_dict())

assert isinstance(User(), Serializable)  # True

# ABC - nominal typing (explicit inheritance required)
class BaseBackend(ABC):
    @abstractmethod
    def connect(self) -> None: ...

    @abstractmethod
    def execute(self, sql: str) -> list: ...

# Must explicitly inherit - catches errors at class definition
class DuckDBBackend(BaseBackend):
    def connect(self) -> None: ...
    def execute(self, sql: str) -> list: ...
```

**Decision rule:** Use Protocol when consumers just need "anything with these methods." Use ABC when providers must explicitly opt-in and you want definition-time errors.

## Functional Composition

```python
from typing import TypeVar, Callable

T = TypeVar("T")

def pipe(value: T, *funcs: Callable) -> T:
    """Apply functions left to right."""
    result = value
    for f in funcs:
        result = f(result)
    return result

# Usage - each step is independently testable
result = pipe(
    raw_data,
    parse_csv,
    remove_nulls,
    normalize_dates,
    validate_schema,
)

# Alternative: method chaining on data objects (Pandas style)
result = (df
    .dropna()
    .rename(columns={"old": "new"})
    .query("age > 18")
    .reset_index())
```

**Choose composition over fluent** when: steps are pure functions, steps are reusable across different pipelines, you want each step independently testable.

**Choose fluent over composition** when: operations are tightly coupled to the object, IDE discoverability matters (`.` shows available operations), the domain has a natural "sentence" structure (query builders).

## Python Dunder Ergonomics

```python
# __call__ - objects that behave like functions
class Validator:
    def __init__(self, schema):
        self.schema = schema

    def __call__(self, data: dict) -> bool:
        return self.schema.validate(data)

validate = Validator(my_schema)
validate({"name": "Alice"})  # Reads naturally

# @property - computed attributes (not Java-style getters)
class Circle:
    def __init__(self, radius: float):
        self.radius = radius

    @property
    def area(self) -> float:
        return 3.14159 * self.radius ** 2

c = Circle(5)
c.area  # Not c.get_area() - this is Python, not Java

# __getattr__ - dynamic APIs (use sparingly)
class APIClient:
    """Only use when the API surface is genuinely dynamic."""
    def __getattr__(self, endpoint: str):
        def call(**params):
            return self._request(endpoint, params)
        return call

# Works but kills IDE support:
client.users(id=1)
client.posts(tag="python")
```
