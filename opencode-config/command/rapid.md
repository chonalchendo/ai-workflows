---
description: Fast iteration mode - quick fixes without extensive planning
---

# /rapid - Fast Iteration Mode

Optimize for speed and iteration velocity. Skip extensive planning and get to implementation quickly.

Arguments: $ARGUMENTS

## When to Use

- Quick bug fixes
- Small feature additions
- Exploratory changes
- Prototyping
- When you know exactly what to do

## When NOT to Use

- Complex architectural changes (use `/architect`)
- Security-sensitive code (use `/review`)
- Large refactors (use `@refactorer`)
- When learning (use `/mentor`)

## Rapid Execution Protocol

### 1. Understand (30 seconds max)
- What exactly needs to change?
- What's the fastest path to working code?

### 2. Execute (immediately)
- Make the change directly
- Use existing patterns - don't reinvent
- Keep changes minimal and focused

### 3. Verify (quick check)
- Does it work? Test it briefly.
- Any obvious issues? Fix them.

## Rapid Mode Rules

- **No extensive planning** - Act first, refine later
- **Minimal changes** - Touch only what's necessary
- **Use existing patterns** - Copy from similar code in the codebase
- **Skip documentation** - Unless explicitly requested
- **Iterate fast** - Ship something, then improve
- **Ask only if blocked** - Make reasonable assumptions otherwise

## Output Style

Keep responses concise:

```
Changed: [what was modified]
Verified: [how it was tested]
Note: [any caveats, if critical]
```

Do not explain decisions unless they're non-obvious. Just ship it.

## mlforge Commands for Verification

```bash
uv run just check-code    # Quick lint
uv run just check-type    # Type check
uv run pytest tests/test_<module>.py -v  # Targeted test
```
