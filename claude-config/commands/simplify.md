---
name: simplify
description: "Simplify AI-generated code by removing unnecessary complexity"
argument-hint: '[<file>|<directory>|--staged] [--analyze-only]'
---

/cw:simplify $ARGUMENTS

Simplify AI-generated code by identifying and removing unnecessary complexity, consolidating patterns, and applying design principles.

## Skills to Load

- **design-review**: Red flag detection, simplification patterns, design principles
- **critical-thinking**: First-principles analysis to question complexity necessity

## Mission

AI agents tend to over-engineer. This command systematically identifies and removes:
- Unnecessary abstractions (classes that should be functions)
- Single-use helpers (inline them)
- Pass-through methods (remove the layer)
- Defensive overkill (handling impossible cases)
- YAGNI violations (code for unused features)
- Over-generic solutions (solving more than required)

## Usage

```
/cw:simplify                     # Simplify staged changes
/cw:simplify --staged            # Simplify staged changes (explicit)
/cw:simplify src/feature.py      # Simplify specific file
/cw:simplify src/module/         # Simplify directory
/cw:simplify --analyze-only      # Report opportunities without changing code
```

---

## Phase 1: Scope

### 1.1 Identify Target

| Input | Action |
|-------|--------|
| No argument / `--staged` | `git diff --cached --name-only` |
| File path | Target that file |
| Directory | Target all code files in directory |

### 1.2 Gather Context

For each target file:
1. Read the file completely
2. Identify the file's purpose (what problem does it solve?)
3. Note test files if they exist

---

## Phase 2: Analyze

Run these checks against each file. **Be specific - cite line numbers.**

### 2.1 Red Flags Scan

Check for these AI-generated code patterns:

| Pattern | Signal | Action |
|---------|--------|--------|
| **Shallow Module** | Interface ≈ implementation size | Inline or merge |
| **Pass-Through Method** | Method just calls another method | Remove layer |
| **Single-Use Helper** | Private function called once | Inline |
| **Over-Split Validation** | Multiple tiny validators | Consolidate |
| **Defensive Overkill** | Checking for impossible states | Remove checks |
| **Comment Repeats Code** | `# increment counter` above `counter += 1` | Delete comment |
| **Over-Generic** | Config/options for single use case | Hardcode for now |
| **Premature Abstraction** | Interface with one implementation | Remove interface |
| **Unused Code** | Dead branches, unreachable code | Delete |

### 2.2 Complexity Check

For functions/methods:
- **LOC > 30**: Consider if doing multiple things
- **Parameters > 4**: Consider parameter object or splitting
- **Nesting > 3 levels**: Consider early returns or extraction
- **Cyclomatic complexity**: Count decision points - simplify if excessive

### 2.3 Performance Quick Scan

Check for obvious inefficiencies:
- **O(n²) in loops**: Nested iterations over same data
- **Repeated computations**: Same calculation done multiple times
- **Unnecessary allocations**: Creating objects in loops that could be reused
- **String concatenation in loops**: Use join() or StringBuilder

### 2.4 First-Principles Question

For each abstraction/class/module, ask:
1. Why does this need to exist as a separate entity?
2. What would break if we inlined/removed it?
3. Is this solving the actual problem or an imagined future problem?

### 2.5 Module Structure Check

For files over ~300 lines, consider if the file should become a Python module (directory with multiple files).

**Signs a file should be split into a module:**
- Multiple distinct responsibilities (e.g., models, validation, API calls, formatting)
- Classes/functions that don't interact with each other
- Clear "sections" separated by large comment blocks
- Import consumers only use a subset of the file's exports

**Signs to keep as single file:**
- All components are tightly coupled
- File is a cohesive unit around one concept
- Splitting would create excessive cross-imports

**Example: When to restructure**

```python
# BEFORE: user_service.py (380 lines)
# Contains: User model, validation functions, database queries,
# email formatting, API response builders

# AFTER: user_service/ module
user_service/
├── __init__.py      # Public API: from .models import User; from .service import create_user
├── models.py        # User dataclass/model (~40 lines)
├── validation.py    # validate_email(), validate_username() (~50 lines)
├── repository.py    # Database operations: get_user(), save_user() (~80 lines)
├── notifications.py # Email formatting and sending (~60 lines)
└── service.py       # High-level operations using above modules (~70 lines)
```

**Key rule:** Only restructure if it genuinely aids navigation and understanding. Don't split just to hit a line count target.

---

## Phase 3: Simplify

**Skip if `--analyze-only` flag is set.**

### 3.1 Prioritize Changes

Order simplifications by impact:
1. **Delete** - Remove dead/unused code (safest)
2. **Inline** - Collapse single-use helpers into callers
3. **Consolidate** - Merge related small functions
4. **Flatten** - Remove unnecessary abstraction layers

### 3.2 Apply Changes

For each simplification:
1. Make the change
2. Verify no syntax errors
3. Document what was changed and why

### 3.3 Preserve Behavior

**Critical rules:**
- Do NOT change public API signatures
- Do NOT change external behavior
- Do NOT remove error handling that could legitimately trigger
- If unsure, keep the code and note it in "Kept As-Is"

---

## Phase 4: Verify

### 4.1 Syntax Check

Run appropriate linter/type checker for the language:
- Python: `ruff check` or `flake8`, `mypy`
- TypeScript: `tsc --noEmit`
- Go: `go vet`

### 4.2 Test Check

If tests exist, run them to verify behavior unchanged.

### 4.3 Review Diff

```bash
git diff [target]
```

Confirm changes are purely structural (no behavior change).

---

## Output Format

### Analysis Report (for `--analyze-only`)

```markdown
## Simplification Opportunities

### File: `path/to/file.ext`

| Line | Pattern | Current | Suggested | Impact |
|------|---------|---------|-----------|--------|
| 15-28 | Single-use helper | `_validate_input()` | Inline into `process()` | -13 lines |
| 45 | Pass-through | `get_data()` calls `_fetch_data()` | Remove wrapper | -5 lines |
| 78-92 | Over-split validation | 4 tiny validators | Single `validate()` | -10 lines |

**Estimated reduction:** 45 lines → 17 lines (62%)
```

### Simplification Report (after changes)

```markdown
## Simplifications Made

### Removed
- `_unused_helper()` at line 34 - never called
- Dead branch in `process()` line 56-62 - condition always false

### Inlined
- `_validate_name()` into `create_user()` - single use, 3 lines
- `_format_output()` into `render()` - single use, adds no clarity

### Consolidated
- Merged `_check_a()`, `_check_b()`, `_check_c()` into `validate()` - all single-use validators

### Flattened
- Removed `DataProcessor` class - was stateless with one method, now a function

### Kept As-Is (with justification)
- `Cache` class - stateful, used in 3 places
- `parse_config()` - complex enough to warrant separation

### Performance Fixes
- Moved `calculate_total()` outside loop at line 78 - was O(n²), now O(n)

---

**Lines:** {before} → {after} ({percent}% reduction)
**Files modified:** {count}
```

---

## Quality Checklist

Before completing, verify:

- [ ] No public API changes
- [ ] No behavior changes (only structural)
- [ ] Linter passes
- [ ] Tests pass (if available)
- [ ] Each "Kept As-Is" has justification
- [ ] Line count documented

---

## When NOT to Simplify

Keep code as-is when:
- It's called from multiple places (not single-use)
- It encapsulates a distinct concept that aids understanding
- It handles legitimate edge cases
- Removing it would make the caller harder to read
- It's part of a public API contract
