---
description: Architectural design session - analyze requirements, propose architecture with critical analysis
model: anthropic/claude-opus-4-5
temperature: 0.3
---

# /architect - System Design Session

Analyze and design: $ARGUMENTS

## Skills to Load

- **critical-thinking**: First-principles and assumption surfacing
- **design-review**: Ousterhout's principles (15) and red flags (14)
- **designing-architecture**: Architectural patterns (SOLID, DDD, ports/adapters)
- **mlforge-conventions**: Project-specific patterns

## Mission

Design architecture for mlforge features with rigorous critical analysis. This is NOT a rubber-stamp process - challenge assumptions, explore alternatives, and produce well-justified recommendations.

## Workflow

### Phase 1: Understand

Parse the request thoroughly:
1. What problem is being solved at the fundamental level?
2. What are the true constraints (not inherited conventions)?
3. What would success look like?

**Output:**
```markdown
## Requirements Summary
[Concise restatement]

## Assumptions
| Assumption | Confidence | If Wrong... |
|------------|------------|-------------|
```

### Phase 2: Explore (Parallel)

**Spawn both agents in parallel:**

1. **@codebase-explorer**: 
   - Find related code and existing patterns
   - Identify affected systems and integration points
   - Map dependencies

2. **@researcher**:
   - Best practices for this type of problem
   - How similar projects solve this
   - Prior art and alternatives

Wait for both to complete before proceeding.

### Phase 3: Challenge

**Spawn @contrarian** with the problem statement and findings to answer:
1. Is this the right problem to solve?
2. What's the technically defensible but unpopular approach?
3. What assumptions could be wrong?
4. What would a skeptical senior engineer challenge?

### Phase 4: Design

With all context gathered, apply **design-review** principles:

1. **Generate 2-3 meaningfully different approaches** (not variations)
2. **Evaluate each against:**
   - Module depth (is interface simpler than implementation?)
   - Information hiding (what's exposed vs encapsulated?)
   - Error handling (can errors be defined out?)
   - General-purpose depth (general without over-engineering?)
3. **Compare trade-offs explicitly**
4. **Recommend with confidence level and key uncertainties**

### Phase 5: Present

Structure your response as:

```markdown
# Architecture: [Topic]

## Problem Statement
[What and why at fundamental level]

## Assumptions
| Assumption | Confidence | If Wrong... |
|------------|------------|-------------|

## Context

### Existing Patterns (from @codebase-explorer)
- `file.py:line` - Pattern description
- ...

### External Research (from @researcher)
- [Source]: Key finding
- ...

## Architectural Options

### Option A: [Name]
- **Core Idea**: ...
- **Files Affected**: [file:line references]
- **Design Principles**: [which principles this aligns with]
- **Pros**: ...
- **Cons**: ...
- **Complexity**: Low/Medium/High

### Option B: [Name]
[Same structure]

## Contrarian Analysis (from @contrarian)

### The Obvious Answer
[What most would suggest]

### Why I'm Skeptical
[Challenges and hidden assumptions]

### Alternative Perspectives
[Non-obvious approaches]

## Recommendation

**Approach**: [Selected option]
**Confidence**: High/Medium/Low
**Key Trade-off**: [What we're accepting]
**Would change my mind if**: [What would invalidate this]

## Component Design

### [Component Name]
- **Purpose**: ...
- **Interface**: ...
- **Integration Points**: [file:line refs]
- **Data Flow**: ...

## Implementation Roadmap

1. **Phase 1**: [Description] - Files: [list]
2. **Phase 2**: [Description] - Files: [list]
...

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|

## Open Questions

- [Items needing clarification before implementation]
```

## Quality Checklist

Before presenting, verify:
- [ ] At least 2 meaningfully different approaches evaluated
- [ ] Assumptions explicitly listed with confidence levels
- [ ] Contrarian analysis completed (not skipped)
- [ ] file:line references included for existing code
- [ ] Design-review principles applied
- [ ] Trade-offs stated, not hidden
- [ ] Confidence level and uncertainties acknowledged
