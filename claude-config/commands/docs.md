---
name: docs
description: "Generate or update documentation"
argument-hint: '[generate|update|readme|docstrings|api <module>]'
---

/cw:docs $ARGUMENTS

Generate or update project documentation.

## Usage

```
/cw:docs                    # Auto-detect what needs updating
/cw:docs generate           # Generate full documentation
/cw:docs update             # Update docs for recent code changes
/cw:docs readme             # Update README.md
/cw:docs docstrings         # Update code docstrings
/cw:docs api <module>       # Generate API docs for specific module
```

## Modes

### Auto (default)

1. Check `git diff` for changed files
2. If `src/` changed -> update docstrings + API docs
3. If major feature added -> suggest full docs update

### Generate

Generate comprehensive documentation:

1. Discover codebase (modules, public API)
2. Setup docs framework (if needed)
3. Generate:
   - `docs/index.md` - Overview
   - `docs/getting-started/` - Installation, quickstart
   - `docs/user-guide/` - Concept guides
   - `docs/api/` - API reference
4. Verify docs build successfully

### Update

Update existing documentation for code changes:

1. Identify changes: `git diff --name-only -- src/`
2. Map changes to docs:
   | Code Change | Docs Affected |
   |-------------|---------------|
   | New function | API docs, user guide |
   | Changed signature | All examples |
   | New CLI command | CLI docs |
3. Update affected files
4. Verify docs build

### README

Update README.md:
- Badges (version, language, license)
- Quick example (must be working code)
- Features list
- Links to documentation

**Note:** Keep README minimal - quick start only, link to full docs.

### Docstrings

Update code docstrings for changed code:

1. Identify changed files: `git diff --name-only -- 'src/**/*.py'`
2. Update/add docstrings (Google-style):
   ```python
   def function(param1: str) -> bool:
       """Short summary.

       Args:
           param1: Description

       Returns:
           Description
       """
   ```

### API

Generate API documentation for specific module:

```
/cw:docs api core        # docs/api/core.md
/cw:docs api store       # docs/api/store.md
```

## Guidelines

- **Accuracy over completeness** - Only document what exists
- **Working examples** - All code must be copy-pasteable
- **Explain WHY, not WHAT** - Code shows what, docs explain reasoning
