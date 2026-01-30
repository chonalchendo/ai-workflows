---
description: Create new examples or update existing examples based on codebase changes
---

# /examples $ARGUMENTS

Create new examples or update existing examples in the `examples/` directory.

## Usage

```
/examples new <description>      # Create a new example with guided workflow
/examples update <description>   # Update ALL examples based on description
```

**Arguments:**
- `new`: Start guided workflow to create a new example
- `update`: Scan and update all examples based on the description
- `<description>`: What the new example should demonstrate OR what updates to apply

**Examples:**
```bash
/examples new "e-commerce product recommendations with user and item features"
/examples update "add MLflow integration to demonstrate the new feature"
/examples update "use the new DynamoDB store instead of Redis"
```

---

## Mode Detection

Parse the first word of `$ARGUMENTS`:
- If `new` → Run NEW Mode workflow
- If `update` → Run UPDATE Mode workflow
- Otherwise → Show usage help

---

## NEW Mode: Create Example

### Phase 1: Requirements Gathering

Use mcp_question to gather information about the new example:

**Question Set 1: Basic Info**
- Example name (e.g., "ecommerce", "timeseries", "clickstream")
- Domain/use case in one sentence
- Primary goal (batch features, online serving, ML pipeline)

**Question Set 2: Entities**
- How many entities? (1-3 typical)
- For each entity: name, join key, surrogate key columns (if any)

**Question Set 3: Features**
- How many feature groups? (1-3 typical)
- For each: name, entity it belongs to, aggregation type (rolling, cumulative, point-in-time)
- Time windows needed? (1d, 7d, 30d)

**Question Set 4: Infrastructure**
- Online serving needed? (Redis/DynamoDB/None)
- ML training pipeline needed? (like fraud-detection example)
- Data source: generate synthetic or user provides?

### Phase 2: Structure Planning

Based on answers, determine structure:

1. **Identify closest existing example** for reference:
   - `transactions` - Simple batch features
   - `transactions-online` - Batch + Redis serving
   - `fraud-detection` - Complete ML pipeline with training
   - `recommendation` - Multi-module, event-based

2. **Propose file structure:**
```
examples/{name}/
├── src/{name}/
│   ├── __init__.py
│   ├── definitions.py
│   ├── features.py
│   ├── entities.py          # If multiple entities
│   ├── main.py               # Demo script
│   ├── train.py              # If ML pipeline needed
│   ├── serve.py              # If online serving needed
│   └── generate_data.py      # If synthetic data
├── data/
│   └── {source}.parquet
├── mlforge.yaml
├── pyproject.toml
└── README.md
```

3. **Get user approval** before proceeding

### Phase 3: Implementation

Create files in order:

1. **pyproject.toml**
```toml
[project]
name = "{name}"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
    "mlforge-sdk",  # Add [duckdb,redis] as needed
]

[tool.uv.sources]
mlforge-sdk = { workspace = true }

[build-system]
requires = ["uv_build>=0.9.16,<0.10.0"]
build-backend = "uv_build"
```

2. **mlforge.yaml**
```yaml
default_profile: dev

profiles:
  dev:
    offline_store:
      KIND: local
      path: ./feature_store
  # Add online profile if needed
```

3. **src/{name}/__init__.py** (empty)

4. **src/{name}/entities.py** - Entity definitions based on requirements

5. **src/{name}/features.py** - Feature definitions with:
   - Proper decorators (@mlf.feature)
   - Rolling metrics if specified
   - Validators where appropriate
   - Tags and descriptions

6. **src/{name}/definitions.py** - Connect everything:
```python
defs = mlf.Definitions(
    name="{name}",
    features=[features],
    offline_store=mlf.LocalStore(path="./feature_store"),
)
```

7. **src/{name}/main.py** - Demo script showing:
   - Building features
   - Getting training data
   - Point-in-time joins

8. **Data generation** (if synthetic):
   - Create `generate_data.py` with realistic sample data
   - Generate parquet files in `data/`

9. **README.md** - Document:
   - What the example demonstrates
   - How to run it
   - Key concepts shown

### Phase 4: Verification

1. **Build features:**
```bash
cd examples/{name}
uv run mlforge build
```

2. **List features:**
```bash
uv run mlforge list features
```

3. **Run main.py:**
```bash
uv run python src/{name}/main.py
```

4. **Report results** to user

---

## UPDATE Mode: Update All Examples

### Phase 1: Analysis

1. **Explore codebase** for recent changes:
   - New features in `src/mlforge/`
   - New integrations (like MLflow)
   - New store types
   - API changes

2. **Parse user description** to understand what updates are needed

3. **Scan all examples:**
   - `examples/transactions/`
   - `examples/transactions-online/`
   - `examples/fraud-detection/`
   - `examples/recommendation/`

4. **Identify update opportunities** for each example based on:
   - The user's description
   - Relevance to each example's purpose

### Phase 2: Proposal

Present a table of proposed changes:

```markdown
## Proposed Updates

| Example | Changes | Relevance |
|---------|---------|-----------|
| transactions | Add MLflow logging to main.py | High - demonstrates basic usage |
| transactions-online | Add MLflow logging to main.py | Medium - similar to transactions |
| fraud-detection | Add MLflow logging to train.py | High - ML pipeline benefits most |
| recommendation | Skip | Low - not ML training focused |
```

For each update, describe:
- Which files will be modified
- What changes will be made
- Why this example benefits

**Get user approval** before proceeding

### Phase 3: Implementation

For each approved example:

1. **Make changes** following existing patterns in that example
2. **Run linting:**
```bash
cd examples/{name}
uv run ruff check --fix src/
uv run ruff format src/
```

3. **Verify example still works:**
```bash
uv run mlforge build
uv run mlforge list features
```

4. **Track progress** with TodoWrite

### Phase 4: Summary

Present summary:

```markdown
## Updates Complete

### transactions
- Modified: `src/transactions/main.py`
- Added: MLflow logging after get_training_data()
- Verified: `mlforge build` ✓

### fraud-detection
- Modified: `src/fraud_detection/train.py`
- Added: MLflow experiment tracking
- Verified: `mlforge build` ✓

### Skipped
- recommendation (not relevant)
```

---

## Key Patterns Reference

### Entity Definition
```python
import mlforge as mlf

user = mlf.Entity(
    name="user",
    join_key="user_id",
    from_columns=["first", "last", "dob"],  # For surrogate keys
)
```

### Feature Definition
```python
@mlf.feature(
    source="data/events.parquet",
    entities=[user],
    timestamp="event_time",
    interval="1d",
    metrics=[mlf.Rolling(
        windows=["7d", "30d"],
        aggregations={"amount": ["sum", "mean", "count"]}
    )],
    validators={"amount": [mlf.greater_than_or_equal(value=0)]},
    tags=["users", "spending"],
    description="User spending aggregations",
)
def user_spend(df: pl.DataFrame) -> pl.DataFrame:
    return df.select(["user_id", "event_time", "amount"])
```

### Definitions
```python
defs = mlf.Definitions(
    name="example-name",
    features=[features],  # Or [user_features, item_features]
    offline_store=mlf.LocalStore(path="./feature_store"),
    online_store=mlf.RedisStore(host="localhost"),  # Optional
)
```

### Training Data Retrieval
```python
training_df = defs.get_training_data(
    features=["user_spend", ("merchant_spend", "1.0.0")],
    entity_df=labels_df,
    timestamp="label_time",
)
```

---

## Error Handling

**Invalid mode:**
```
Error: First argument must be 'new' or 'update'.

Usage:
  /examples new <description>     # Create new example
  /examples update <description>  # Update existing examples
```

**Build fails:**
```
Offer: 1) Show full error  2) Fix and retry  3) Skip this example
```

**No examples need updates:**
```
Analysis complete. No examples require updates for: "{description}"

The existing examples already demonstrate this feature, or it's not applicable.
```

---

## References

- Existing examples: `examples/`
- Example patterns: `examples/fraud-detection/` (most complete)
- mlforge API: `src/mlforge/__init__.py`
- Feature decorator: `src/mlforge/core.py`
