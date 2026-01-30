---
description: Implement a feature from roadmap with guided checkpoints and critical analysis
---

Implement a roadmap feature with guided checkpoints.

Arguments: $ARGUMENTS

## Usage

```
/feature <version> <feature-name>              # Full workflow (all phases)
/feature <version> <feature-name> --plan       # Plan with critical analysis
/feature <version> <feature-name> --implement  # Implement from existing plan
/feature <version> <feature-name> --verify     # Verify and document
/feature <version> <feature-name> --review     # Final code review
/feature <version> <feature-name> --quick      # Phases 2+3 combined
```

- `version`: Target version (e.g., v0.7.0)
- `feature-name`: Feature name matching roadmap file

## Skills to Load

- **critical-thinking**: First-principles and contrarian analysis (Phase 1)
- **git-workflow**: Branching and worktrees
- **design-review**: Code review criteria and simplification
- **designing-tests**: Testing strategy and mlforge patterns
- **verification**: Feature validation in examples
- **mlforge-conventions**: Project coding standards

## Workflow Overview

```
Phase 1: Plan ──► Phase 2: Implement ──► Phase 3: Verify ──► Phase 4: Review ──► /commit
   │                    │                     │                   │
   ▼                    ▼                     ▼                   ▼
CHECKPOINT 1       CHECKPOINT 2          CHECKPOINT 3        CHECKPOINT 4
(Plan + Challenge) (Code + Tests)        (Examples + Docs)   (Final Review)
```

---

## Phase 1: Plan (`--plan`)

### 1.1 Locate Spec

Find: `roadmap/{version}/{feature-name}.md`
- If missing: offer to create from `roadmap/FEATURE_TEMPLATE.md`

### 1.2 Extract from Spec

- Summary and motivation
- API design
- Files to modify/create
- Definition of Done
- Test strategy

### 1.3 Explore Codebase

Use @codebase-explorer for:
- Related files and patterns
- Similar implementations to reference
- Potential conflicts or dependencies

### 1.4 Critical Analysis

**Load `critical-thinking` skill** and apply:

#### First-Principles Check
- Why does this feature need to exist?
- What problem does it solve at the fundamental level?
- Could a simpler approach achieve the same goal?

#### Assumption Surfacing
| Assumption | Confidence | If Wrong... |
|------------|------------|-------------|
| (from spec) | High/Med/Low | (consequence) |

#### Contrarian Challenge

**Spawn @contrarian** to answer:
1. Is this the right feature to build? Why or why not?
2. What's the technically defensible but unpopular view on this approach?
3. What alternatives would a skeptical senior engineer suggest?
4. What are we taking for granted in this spec?

### 1.5 Create Plan

- Files to create (with purpose)
- Files to modify (with specific changes)
- Implementation order
- Potential challenges
- **Contrarian concerns to address** (from 1.4)

**CHECKPOINT 1**: Present plan AND contrarian analysis. Get user approval.

Output format:
```markdown
## Feature Plan: {feature-name}

### What We're Building
[Summary from spec]

### Critical Analysis
**Key Assumptions**: [List]
**Contrarian View**: [From @contrarian]
**Our Response**: [How we address or accept the concern]

### Implementation Plan
[Files, order, approach]

### Risks & Mitigations
[From critical analysis]
```

---

## Phase 2: Implement (`--implement`)

### Required Todos

When creating your todo list, you MUST include these items explicitly:
- [ ] Branch: Create git worktree
- [ ] Code: Implement per plan
- [ ] Lint: Run check-code, check-type, check-format
- [ ] **SIMPLIFY (MANDATORY)**: Run design-review checklist - document what was removed/inlined/consolidated
- [ ] Test: Write tests, run check-test and check-coverage

**IMPORTANT**: The Simplify step is NOT optional. It catches over-engineering, unnecessary abstractions, and code that can be inlined. You must complete it and document the outcome.

### 2.1 Branch (Git Worktree)

```bash
git fetch origin release/v{version}
git worktree add ../mlforge-{feature-name} -b feature/{feature-name} origin/release/v{version}
cd ../mlforge-{feature-name}
```

See `git-workflow` skill for details.

### 2.2 Code

- Create/modify files per plan
- Include type hints and docstrings
- Follow `mlforge-conventions` skill
- **Address contrarian concerns** from Phase 1 plan

### 2.3 Lint

```bash
uv run just check-code && uv run just check-type && uv run just check-format
```

Fix with `uv run just format`.

### 2.4 Simplify (MANDATORY - DO NOT SKIP)

This step is critical. Load `design-review` skill and apply:

1. **Red Flags Checklist**: Check all 14 red flags
2. **Simplification Checklist**:
   - YAGNI: Delete code for features not in scope
   - Over-generic: Is code solving more than required?
   - Unused abstractions: Classes that could be functions? Inline them
   - Single-use functions: Used only once? Consider inlining
   - Fragmented flow: Can reader follow logic without jumping between files?

3. **Document Output** (required):
   ```markdown
   ## Simplifications Made

   ### Removed
   - [What was deleted and why]

   ### Consolidated
   - [What was merged and why]

   ### Inlined
   - [What was inlined and why]

   ### Kept As-Is (with justification)
   - [What looked like it could be simplified but was kept, and why]

   **Lines reduced:** X -> Y (Z% reduction) OR "No simplifications needed - code reviewed"
   ```

**You cannot proceed to CHECKPOINT 2 until simplification is documented.**

### 2.5 Test

- Write tests using `test-patterns` skill
- Use fixtures from `tests/conftest.py`
- Run: `uv run just check-test && uv run just check-coverage`

**CHECKPOINT 2**: Show `git diff --stat`, simplification output, and test results. Get approval.

---

## Phase 3: Verify (`--verify`)

### 3.1 Verify in Examples

Use `verification` skill:
1. Update applicable example in `examples/`
2. Run CLI commands:
   ```bash
   uv run mlforge build
   uv run mlforge list features
   uv run mlforge inspect {feature}
   ```
3. Validate output matches spec

### 3.2 Documentation

1. Update docstrings for changed files
2. Update docs if user-facing API changed

**CHECKPOINT 3**: Present verification summary. Proceed to review.

---

## Phase 4: Review (`--review`)

### 4.1 Code Review

Use @code-reviewer (enhanced with critical-thinking):
- Design principles analysis
- Red flags detection
- Bug pattern hunting
- **Non-obvious concerns** (critical thinking)
- **Alternative approaches** considered

### 4.2 Final Validation

- Revisit contrarian concerns from Phase 1 - were they addressed?
- Any new concerns from implementation?
- Confidence assessment

**CHECKPOINT 4**: Present review summary. Ready for `/commit`.

Output format:
```markdown
## Review Summary: {feature-name}

### Code Quality
[From @code-reviewer]

### Contrarian Concerns Resolution
| Original Concern | Resolution | Status |
|-----------------|------------|--------|
| ... | ... | Addressed/Accepted/Deferred |

### Recommendation
[Ready to merge / Needs work / Concerns to discuss]
```

---

## Quick Mode (`--quick`)

Combines Phase 2 + 3 into single checkpoint:
1. Implement + lint + simplify (MANDATORY)
2. Test + verify
3. Single approval before Phase 4

---

## Error Handling

**Spec not found:**
```
Offer: 1) Create from template  2) Search similar names  3) Cancel
```

**Tests failing:**
```
Offer: 1) Fix failing tests  2) Show detailed output  3) Skip (not recommended)
```

**Phase flag without prior phases:**
- `--implement` without plan: Warn, offer to run `--plan` first
- `--verify` without implementation: Warn, check for uncommitted changes
- `--review` without verification: Proceed but note verification not confirmed

---

## Cleanup (after merge)

```bash
cd /path/to/mlforge
git worktree remove ../mlforge-{feature-name}
git branch -d feature/{feature-name}
```
