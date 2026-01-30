---
name: feature
description: "Implement a feature with guided checkpoints"
argument-hint: '<feature-name> [--plan|--implement|--verify|--review|--quick]'
---

/cw:feature $ARGUMENTS

Implement a feature with guided checkpoints and critical analysis.

## Usage

```
/cw:feature <feature-name>              # Full workflow (all phases)
/cw:feature <feature-name> --plan       # Plan with critical analysis
/cw:feature <feature-name> --implement  # Implement from existing plan
/cw:feature <feature-name> --verify     # Verify and document
/cw:feature <feature-name> --review     # Final code review
/cw:feature <feature-name> --quick      # Phases 2+3 combined
```

## Skills to Load

- **critical-thinking**: First-principles and contrarian analysis (Phase 1)
- **design-review**: Code review criteria and simplification
- **designing-tests**: Testing strategy

## Workflow Overview

```
Phase 1: Plan --> Phase 2: Implement --> Phase 3: Verify --> Phase 4: Review --> Commit
   |                    |                     |                   |
   v                    v                     v                   v
CHECKPOINT 1       CHECKPOINT 2          CHECKPOINT 3        CHECKPOINT 4
(Plan + Challenge) (Code + Tests)        (Examples + Docs)   (Final Review)
```

---

## Phase 1: Plan (`--plan`)

### 1.1 Locate Spec

Find feature specification or requirements document.
- If missing: offer to create from template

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
2. What's the technically defensible but unpopular view?
3. What alternatives would a skeptical senior engineer suggest?
4. What are we taking for granted in this spec?

### 1.5 Create Plan

- Files to create (with purpose)
- Files to modify (with specific changes)
- Implementation order
- Potential challenges
- **Contrarian concerns to address** (from 1.4)

**CHECKPOINT 1**: Present plan AND contrarian analysis. Get user approval.

---

## Phase 2: Implement (`--implement`)

### Required Todos

When creating your todo list, include these items explicitly:
- [ ] Branch: Create feature branch
- [ ] Code: Implement per plan
- [ ] Lint: Run lint, type, format checks
- [ ] **SIMPLIFY (MANDATORY)**: Run design-review checklist - document what was removed/inlined/consolidated
- [ ] Test: Write tests, run test suite

**IMPORTANT**: The Simplify step is NOT optional.

### 2.1 Branch

Create feature branch from appropriate base.

### 2.2 Code

- Create/modify files per plan
- Include type hints and docstrings
- **Address contrarian concerns** from Phase 1 plan

### 2.3 Lint

Run all lint/type/format checks. Fix any issues.

### 2.4 Simplify (MANDATORY - DO NOT SKIP)

Load `design-review` skill and apply:

1. **Red Flags Checklist**: Check all red flags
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

- Write tests
- Run test suite
- Verify coverage

**CHECKPOINT 2**: Show `git diff --stat`, simplification output, and test results. Get approval.

---

## Phase 3: Verify (`--verify`)

### 3.1 Verify in Examples

1. Update applicable examples
2. Run verification commands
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
- **Non-obvious concerns**
- **Alternative approaches** considered

### 4.2 Final Validation

- Revisit contrarian concerns from Phase 1 - were they addressed?
- Any new concerns from implementation?
- Confidence assessment

**CHECKPOINT 4**: Present review summary. Ready for commit.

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
