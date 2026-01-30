---
name: design-review
description: Design principles, code red flags, and simplification patterns for reviewing code quality
---

## Design Principles

From Ousterhout's "A Philosophy of Software Design":

| # | Principle | Check |
|---|-----------|-------|
| 1 | **Complexity is Incremental** | Is this change adding subtle complexity? |
| 2 | **Working Code Isn't Enough** | Is this clear and maintainable, or just "working"? |
| 3 | **Continual Investment** | Did we leave this cleaner than we found it? |
| 4 | **Deep Modules** | Is interface small relative to functionality? |
| 5 | **Simple Common Usage** | Is the common case trivial to write? |
| 6 | **Simple Interface > Simple Impl** | Is complexity hidden inside, not pushed to callers? |
| 7 | **General-Purpose Depth** | Is this general enough without over-engineering? |
| 8 | **Separate Concerns** | Are special cases leaking into general code? |
| 9 | **Layer Abstraction** | Does each layer provide meaningful transformation? |
| 10 | **Pull Complexity Down** | Are callers doing work the module should handle? |
| 11 | **Define Errors Out** | Can we change design so this error can't happen? |
| 12 | **Design It Twice** | Did we consider alternatives? |
| 13 | **Non-Obvious Comments** | Do comments explain *why*, not *what*? |
| 14 | **Design for Reading** | Would a new reader understand this quickly? |
| 15 | **Abstractions Over Features** | Are we building composable blocks or tangled features? |

## Code Red Flags

| # | Red Flag | Severity | Action | Root Cause |
|---|----------|----------|--------|------------|
| 1 | **Shallow Module** | Warning | Inline it | Module boundary in wrong place |
| 2 | **Information Leakage** | Critical | Centralize | Missing abstraction |
| 3 | **Temporal Decomposition** | Warning | Restructure by *what* | Organized by workflow instead of information |
| 4 | **Overexposure** | Warning | Simplify interface | Interface not designed for common case |
| 5 | **Pass-Through Method** | Warning | Remove or differentiate | Unnecessary layer |
| 6 | **Repetition** | Warning | Consolidate into helper | Missing helper/abstraction |
| 7 | **Special-General Mixture** | Warning | Separate concerns | Concerns not separated |
| 8 | **Conjoined Methods** | Critical | Merge or restructure | Methods share too much state |
| 9 | **Comment Repeats Code** | Minor | Delete comment | Comment adds no value |
| 10 | **Implementation in Docs** | Minor | Abstract | Docs expose internals |
| 11 | **Vague Name** | Minor | Rename | Bad: data, info, temp, result, item, value, process, handle |
| 12 | **Hard to Pick Name** | Warning | Redesign | Difficulty signals design problem |
| 13 | **Hard to Describe** | Warning | Decompose | Requires too much text to explain |
| 14 | **Non-Obvious Code** | Critical | Refactor | Can't understand without tracing execution |

## First-Principles Validation

Before accepting any design:

| Question | Check |
|----------|-------|
| **Why this approach?** | Can you justify from fundamentals, not "it's how it's done"? |
| **What assumptions?** | List 3 assumptions this depends on. Are they valid? |
| **Alternative considered?** | Was at least one meaningfully different approach evaluated? |

## Non-Consensus Alternatives

For each major design decision, ask:
- What's the technically defensible but less popular approach?
- What would someone with a different background suggest?
- What trade-off are we making that we haven't acknowledged?

| Decision | Conventional Choice | Alternative | Trade-off |
|----------|--------------------|-----------  |-----------|
| ... | ... | ... | ... |

## Simplification Checklist

**Core Question:** Does every line directly contribute to completing the task?

### Avoid Over-Engineering
- [ ] **YAGNI**: Delete code for features not in scope
- [ ] **Over-generic**: Is code solving more than required?
- [ ] **Unused abstractions**: Classes that could be functions? Inline them
- [ ] **Defensive overkill**: Handling edge cases that can't occur?

### Avoid Over-Splitting
- [ ] **Single-use functions**: Used only once? Consider inlining
- [ ] **Fragmented flow**: Can reader follow logic without jumping between files?
- [ ] **Premature abstraction**: Creating helpers "in case" needed later?

**Rule of thumb:** A function should exist if it (a) is called from multiple places, OR (b) encapsulates a distinct concept that aids understanding.

## Simplification Examples

**Over-split (bad):**
```python
def _validate_not_empty(value: str) -> bool:
    return len(value) > 0

def _validate_max_length(value: str, max_len: int) -> bool:
    return len(value) <= max_len

def validate_name(name: str) -> bool:
    if not _validate_not_empty(name):
        return False
    if not _validate_max_length(name, 100):
        return False
    return True
```

**Simple (good):**
```python
def validate_name(name: str) -> bool:
    """Name must be 1-100 characters."""
    return 0 < len(name) <= 100
```

**Unnecessary abstraction (bad):**
```python
class ResultBuilder:
    def __init__(self):
        self.items = []
    def add(self, item):
        self.items.append(item)
    def build(self) -> list:
        return self.items

builder = ResultBuilder()
for x in data:
    builder.add(process(x))
result = builder.build()
```

**Simple (good):**
```python
result = [process(x) for x in data]
```

## Review Output Format

After reviewing code:

```markdown
## Simplifications Made

### Removed
- Deleted `_helper()` - only called once, inlined

### Consolidated  
- Merged `_load()` and `_parse()` into single `load()`

### Inlined
- `_check_exists()` was single-use, inlined into `process_file()`

### Kept As-Is (with justification)
- `Transform` class - used in 3 places, encapsulates distinct concept

**Lines reduced:** X -> Y (Z% reduction)
```

If no simplifications needed: "Reviewed for simplification - no changes needed."
