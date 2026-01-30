---
name: challenge
description: "Force deep multi-perspective analysis on any topic"
argument-hint: '<topic, decision, or approach>'
---

/cw:challenge $ARGUMENTS

Analyze this with rigorous critical thinking: $ARGUMENTS

## Your Mission

Challenge this topic/decision/approach from multiple angles. This is not a rubber-stamp - find the hard questions.

## Skills to Load

- **critical-thinking**: Full framework for analysis

## Required Sections

### 1. Assumption Surfacing

What are we taking for granted here? List at least 3 assumptions with confidence levels and consequences if wrong.

### 2. First-Principles Analysis

Ignore how this is "usually done". Derive requirements from fundamentals:

- What problem are we actually solving?
- What are the true constraints (not inherited conventions)?
- What would a solution look like starting from scratch?

### 3. Contrarian View

Present the technically defensible but unpopular position. Not devil's advocate for its own sake - find the genuinely non-obvious insight.

### 4. Multi-Path Exploration

Generate at least 2 meaningfully different approaches. Compare trade-offs explicitly.

### 5. Self-Challenge

Argue against the leading option. What's its biggest weakness? When would a different approach clearly win?

### 6. Synthesis

Only now, make a recommendation. Include:

- Confidence level (High/Medium/Low)
- Key uncertainties
- What would change your mind

## Output Format

Use this structure for your response:

```markdown
# Challenge Analysis: [Topic]

## Assumptions We're Making

| Assumption | Confidence | If Wrong... |
| ---------- | ---------- | ----------- |

## First Principles

[Derived requirements, not pattern-matched]

## The Contrarian Take

[Non-obvious perspective]

## Alternative Approaches

| Approach | Core Idea | Trade-off |
| -------- | --------- | --------- |

## Strongest Objection to Leading Option

[Best argument against]

## Recommendation

**Approach**: ...
**Confidence**: High/Med/Low
**Key Uncertainty**: ...
**Would change my mind if**: ...
```
