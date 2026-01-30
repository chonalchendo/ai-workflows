---
name: skill-authoring
description: Design and write effective Claude skills following Anthropic's official best practices. Use when creating new skills, reviewing skill quality, or improving existing skills. Covers descriptions, progressive disclosure, content organization, and validation patterns.
---

# Skill Authoring

Design and write effective Claude skills following Anthropic's official best practices.

## Core Principles

| Principle | Guidance |
|-----------|----------|
| **Concise is key** | Claude is already very smart. Only add context Claude doesn't already have. |
| **Progressive disclosure** | Load information in stages: metadata → instructions → resources |
| **Degrees of freedom** | Match specificity to task fragility |
| **Test with real usage** | Build evaluations before writing extensive documentation |

## Skill Structure

```
skill-name/
├── SKILL.md              # Main instructions (< 500 lines)
├── reference.md          # Additional details (loaded as needed)
├── examples.md           # Usage examples (loaded as needed)
└── scripts/              # Utility scripts (executed, not loaded)
    └── validate.py
```

### Three Loading Levels

| Level | When Loaded | Content |
|-------|-------------|---------|
| **1: Metadata** | Always (startup) | `name` and `description` from frontmatter |
| **2: Instructions** | When triggered | SKILL.md body |
| **3: Resources** | As needed | Additional files, scripts |

## Writing Effective Descriptions

The description is critical for skill discovery. Must include WHAT it does AND WHEN to use it.

**Always write in third person.** The description is injected into the system prompt.

### Good Descriptions

```yaml
# Specific + triggers
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
```

```yaml
# Action-oriented + context
description: Generate descriptive commit messages by analyzing git diffs. Use when the user asks for help writing commit messages or reviewing staged changes.
```

### Bad Descriptions

```yaml
description: Helps with documents  # Too vague
description: I can help you process files  # Wrong POV
description: Processes data  # No triggers
```

### Description Checklist

- [ ] Third person voice
- [ ] States what the skill does
- [ ] States when to use it (triggers)
- [ ] Includes key terms users might say
- [ ] Under 1024 characters

## Degrees of Freedom

Match instruction specificity to task fragility.

| Freedom Level | When to Use | Example |
|--------------|-------------|---------|
| **High** | Multiple valid approaches, context-dependent | "Analyze code structure and suggest improvements" |
| **Medium** | Preferred pattern exists, some variation OK | Template with "customize as needed" |
| **Low** | Fragile operations, consistency critical | "Run exactly this script: `python migrate.py --verify`" |

**Analogy:**
- **Narrow bridge with cliffs**: Exact instructions, guardrails (database migrations)
- **Open field**: General direction, trust Claude to find best route (code reviews)

## Content Organization

### Keep SKILL.md Under 500 Lines

Split larger content into separate files.

### References One Level Deep

```markdown
# Good - direct from SKILL.md
**Basic usage**: [in SKILL.md]
**Advanced**: See [advanced.md](advanced.md)
**Reference**: See [reference.md](reference.md)

# Bad - nested references
SKILL.md → advanced.md → details.md → actual info
```

### Table of Contents for Long Files

For files over 100 lines:

```markdown
# API Reference

## Contents
- Authentication and setup
- Core methods
- Error handling
- Examples

## Authentication and setup
...
```

## Common Patterns

### Template Pattern

Provide output format templates:

````markdown
## Report structure

Use this template:

```markdown
# [Title]

## Summary
[One-paragraph overview]

## Key findings
- Finding 1
- Finding 2

## Recommendations
1. Recommendation 1
2. Recommendation 2
```
````

### Examples Pattern

Input/output pairs for quality-dependent tasks:

````markdown
## Commit message format

**Example 1:**
Input: Added user authentication with JWT
Output:
```
feat(auth): implement JWT-based authentication
```

**Example 2:**
Input: Fixed date display bug in reports
Output:
```
fix(reports): correct date formatting in timezone conversion
```
````

### Conditional Workflow Pattern

Guide through decision points:

```markdown
## Document workflow

1. Determine modification type:
   - **Creating new?** → Follow "Creation workflow"
   - **Editing existing?** → Follow "Editing workflow"

2. Creation workflow:
   - Build from scratch
   - Export to format

3. Editing workflow:
   - Unpack existing
   - Modify content
   - Validate changes
   - Repack
```

### Checklist Pattern

For complex multi-step tasks:

````markdown
## Processing workflow

Copy and track progress:

```
Progress:
- [ ] Step 1: Analyze input
- [ ] Step 2: Validate format
- [ ] Step 3: Process data
- [ ] Step 4: Verify output
```
````

## Feedback Loops

Implement validation for quality-critical tasks:

```markdown
## Edit process

1. Make changes
2. **Validate immediately**: `python validate.py`
3. If validation fails:
   - Review error message
   - Fix issues
   - Validate again
4. **Only proceed when validation passes**
```

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| **Verbose explanations** | Claude already knows basics | Delete obvious content |
| **Too many options** | Confusing | Provide sensible default |
| **Vague descriptions** | Poor discovery | Add specifics and triggers |
| **Time-sensitive info** | Becomes wrong | Use "old patterns" section |
| **Deeply nested refs** | Partial reads | Keep one level deep |
| **Windows paths** | Cross-platform errors | Use forward slashes |
| **Magic constants** | Unclear purpose | Document why each value |

### Conciseness Examples

**Bad (verbose):**
```markdown
PDF (Portable Document Format) files are a common file format that contains
text, images, and other content. To extract text from a PDF, you'll need to
use a library. There are many libraries available...
```

**Good (concise):**
````markdown
Extract text with pdfplumber:

```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

## Evaluation-Driven Development

Build evaluations BEFORE extensive documentation.

1. **Identify gaps**: Run Claude on tasks without skill, document failures
2. **Create evaluations**: Build 3 scenarios testing gaps
3. **Establish baseline**: Measure performance without skill
4. **Write minimal content**: Just enough to pass evaluations
5. **Iterate**: Execute evaluations, refine based on results

## Iterative Development with Claude

Work with "Claude A" (expert) to create skills for "Claude B" (user).

1. Complete task without skill, note what context you provide
2. Ask Claude A to create skill capturing that context
3. Review for conciseness: "Remove explanations Claude already knows"
4. Test with Claude B on similar tasks
5. Observe behavior, iterate with Claude A

## Quality Checklist

### Core Quality
- [ ] Description specific with triggers
- [ ] SKILL.md under 500 lines
- [ ] No time-sensitive information
- [ ] Consistent terminology
- [ ] Concrete examples
- [ ] One-level-deep references
- [ ] Clear workflow steps

### Testing
- [ ] Tested with real scenarios
- [ ] Works with target models (Haiku/Sonnet/Opus)
- [ ] Feedback incorporated

## Naming Conventions

Use **gerund form** (verb + -ing) for skill names:

**Good:**
- `processing-pdfs`
- `analyzing-spreadsheets`
- `writing-documentation`

**Acceptable:**
- `pdf-processing` (noun phrase)
- `process-pdfs` (action-oriented)

**Avoid:**
- `helper`, `utils`, `tools` (vague)
- `anthropic-*`, `claude-*` (reserved)
