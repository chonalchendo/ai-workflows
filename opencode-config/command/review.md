---
description: Comprehensive multi-perspective code review
---

# /review - Multi-Perspective Code Review

Comprehensive code review analyzing security, quality, and test coverage from multiple perspectives.

Arguments: $ARGUMENTS

## Usage

```
/review                    # Review recent changes (git diff)
/review <file>             # Review specific file
/review <directory>        # Review all files in directory
/review --security         # Focus on security only
/review --quality          # Focus on code quality only
```

## Review Protocol

### Phase 1: Gather Context

1. Identify files to review:
   - If arguments provided: use those files
   - If no arguments: `git diff --name-only HEAD~1` for recent changes

2. Understand the scope:
   - What is the purpose of this code?
   - What changed and why?
   - Are there related tests?

### Phase 2: Multi-Perspective Analysis

Launch parallel reviews from different perspectives:

#### Security Review (@security-auditor)
- Input validation and sanitization
- Authentication and authorization
- Sensitive data handling
- Injection vulnerabilities
- OWASP Top 10 compliance

#### Quality Review (@code-reviewer)
- Code readability and clarity
- Function and variable naming
- Single responsibility principle
- DRY violations
- Error handling patterns

#### Test Coverage Review
- Are critical paths tested?
- Test quality and assertions
- Missing edge case tests

### Phase 3: Synthesize Findings

Categorize issues by severity:

| Severity | Criteria | Action |
|----------|----------|--------|
| **Critical** | Security vulnerabilities, data loss risks | Must fix before merge |
| **Major** | Significant bugs, maintainability blockers | Should fix |
| **Minor** | Style issues, small improvements | Nice to fix |
| **Info** | Suggestions, patterns to consider | Optional |

## Output Format

```
## Review Summary

**Files Reviewed**: [list]
**Overall Assessment**: [Pass / Pass with Notes / Needs Changes / Block]

---

## Critical Issues
[Must be fixed before merge]

### Issue 1: [Title]
- **Location**: file:line
- **Problem**: [Description]
- **Risk**: [What could go wrong]
- **Fix**: [Recommended solution]

---

## Major Issues
[Should be fixed, may require discussion]

---

## Minor Issues
[Nice to fix, not blocking]

---

## Positive Observations
[Good patterns to highlight]

---

## Recommendations
[General improvements for the codebase]
```

## Review Standards

### What to Flag
- Any potential security vulnerability
- Performance issues in hot paths
- Violations of mlforge conventions
- Missing error handling
- Untested critical paths
- Code that's hard to understand

### What NOT to Flag
- Personal style preferences
- Minor formatting (auto-formatters handle this)
- Hypothetical future problems (YAGNI)
- Changes outside the review scope

## Review Attitude

- **Be constructive** - Suggest solutions, not just problems
- **Be specific** - Point to exact lines and provide examples
- **Be balanced** - Acknowledge good code, not just issues
- **Be humble** - Ask questions before assuming bugs
- **Be actionable** - Every comment should have a clear next step

## Skills to Load

- **design-review**: For Ousterhout's principles and red flags
- **mlforge-conventions**: For project-specific patterns
