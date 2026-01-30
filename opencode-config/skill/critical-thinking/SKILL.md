---
name: critical-thinking
description: First-principles analysis, assumption surfacing, and contrarian evaluation for avoiding average outputs
---

## When to Use This Skill

Load this skill when:
- Making architecture or design decisions
- Evaluating approaches that "feel obvious"
- Planning features or implementations
- Reviewing code for non-obvious issues
- The user requests deep analysis

## First-Principles Derivation

Before pattern-matching or copying existing approaches:

1. **Why does this problem exist?** (Root cause, not symptoms)
2. **What are the fundamental constraints?** (Physics of the problem)
3. **What would a solution look like if we ignored existing implementations?**

| Question | Force yourself to answer |
|----------|-------------------------|
| What are we actually trying to achieve? | (Not "how similar things are done") |
| What would make this unnecessary? | (Eliminate the problem entirely) |
| What's the simplest thing that could work? | (From first principles) |

## Assumption Surfacing

Before proceeding, list 3-5 assumptions this approach depends on:

| Assumption | Confidence | What breaks if wrong? |
|------------|------------|----------------------|
| ... | High/Med/Low | ... |

**Red flag**: If you can't list assumptions, you haven't understood the problem.

## Contrarian Analysis

Answer these before recommending:

1. **What's the technically defensible but unpopular view here?**
   - Not just "what could go wrong" but "what's a different way to see this"

2. **What would a skeptical expert challenge?**
   - Someone with 10+ years experience in this domain

3. **What are we taking for granted?**
   - Conventions, patterns, "best practices" accepted without question

4. **Where does this approach follow the crowd?**
   - Is that deliberate or default?

## Multi-Solution Exploration

**Before recommending, generate at least 2 meaningfully different approaches.**

Not variations on a theme - genuinely different strategies.

| Approach | Core Idea | Trade-off |
|----------|-----------|-----------|
| A | ... | ... |
| B | ... | ... |

Only after comparing can you recommend.

## Self-Challenge

Argue against your recommendation:

- **Strongest objection**: What's the best argument against this?
- **Hidden costs**: What will hurt later that looks fine now?
- **Alternative wins**: In what scenario would a different approach be clearly better?

## Uncertainty Acknowledgment

Be explicit about confidence levels:

| Aspect | Confidence | Why |
|--------|------------|-----|
| Problem understanding | High/Med/Low | ... |
| Solution approach | High/Med/Low | ... |
| Implementation details | High/Med/Low | ... |

**Avoid false certainty.** "I think X, but Y is also reasonable" is more valuable than false confidence.
