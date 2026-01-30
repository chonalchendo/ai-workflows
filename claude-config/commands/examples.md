---
name: examples
description: "Create or update examples"
argument-hint: '<new|update> <description>'
---

/cw:examples $ARGUMENTS

Create new examples or update existing examples in the `examples/` directory.

## Usage

```
/cw:examples new <description>      # Create a new example with guided workflow
/cw:examples update <description>   # Update ALL examples based on description
```

**Arguments:**
- `new`: Start guided workflow to create a new example
- `update`: Scan and update all examples based on the description
- `<description>`: What the new example should demonstrate OR what updates to apply

## Mode Detection

Parse the first word of arguments:
- If `new` -> Run NEW Mode workflow
- If `update` -> Run UPDATE Mode workflow
- Otherwise -> Show usage help

---

## NEW Mode: Create Example

### Phase 1: Requirements Gathering

Gather information about the new example:

**Basic Info**
- Example name (e.g., "ecommerce", "timeseries", "clickstream")
- Domain/use case in one sentence
- Primary goal

**Structure**
- How many components/entities?
- What integrations are needed?

### Phase 2: Structure Planning

Based on answers, determine structure:

1. **Identify closest existing example** for reference
2. **Propose file structure**
3. **Get user approval** before proceeding

### Phase 3: Implementation

Create files in order:
1. Configuration files
2. Core code
3. Demo/main script
4. Data generation (if synthetic)
5. README.md

### Phase 4: Verification

1. Build/run the example
2. Verify it works as expected
3. Report results to user

---

## UPDATE Mode: Update All Examples

### Phase 1: Analysis

1. **Explore codebase** for recent changes
2. **Parse user description** to understand what updates are needed
3. **Scan all examples** in `examples/`
4. **Identify update opportunities** for each example

### Phase 2: Proposal

Present a table of proposed changes:

```markdown
## Proposed Updates

| Example | Changes | Relevance |
|---------|---------|-----------|
| example-a | Add new feature | High |
| example-b | Update imports | Medium |
| example-c | Skip | Low - not relevant |
```

**Get user approval** before proceeding

### Phase 3: Implementation

For each approved example:
1. **Make changes** following existing patterns
2. **Run linting/formatting**
3. **Verify example still works**
4. **Track progress**

### Phase 4: Summary

Present summary of all changes made and verification results.

---

## Error Handling

**Invalid mode:**
```
Error: First argument must be 'new' or 'update'.

Usage:
  /cw:examples new <description>     # Create new example
  /cw:examples update <description>  # Update existing examples
```

**Build fails:**
```
Offer: 1) Show full error  2) Fix and retry  3) Skip this example
```

**No examples need updates:**
```
Analysis complete. No examples require updates for: "{description}"
```
