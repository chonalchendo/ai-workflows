---
description: Generate or update documentation
agent: documenter
---

Generate or update project documentation.

Arguments: $ARGUMENTS

## Usage

```
/docs                    # Auto-detect what needs updating
/docs generate           # Generate full MkDocs documentation
/docs update             # Update docs for recent code changes
/docs readme             # Update README.md
/docs docstrings         # Update Python docstrings
/docs api <module>       # Generate API docs for specific module
```

## Modes

### Auto (default)

1. Check `git diff` for changed files
2. If `src/` changed -> update docstrings + API docs
3. If major feature added -> suggest full docs update

### Generate

Generate comprehensive MkDocs documentation:

1. Discover codebase (modules, public API)
2. Setup MkDocs (if needed)
3. Generate:
   - `docs/index.md` - Overview
   - `docs/getting-started/` - Installation, quickstart
   - `docs/user-guide/` - Concept guides
   - `docs/api/` - API reference
4. Verify: `uv run mkdocs build --strict`

### Update

Update existing documentation for code changes:

1. Identify changes: `git diff --name-only -- src/`
2. Map changes to docs:
   | Code Change | Docs Affected |
   |-------------|---------------|
   | New function | API docs, user guide |
   | Changed signature | All examples |
   | New CLI command | `docs/cli.md` |
3. Update affected files
4. Verify: `uv run mkdocs build --strict`

### README

Update README.md:
- Badges (version, Python, license)
- Quick example (must be working code)
- Features list
- Links to documentation

**Note:** Keep README minimal - quick start only, link to full docs.

### Docstrings

Update Python docstrings for changed code:

1. Identify changed files: `git diff --name-only -- 'src/mlforge/*.py'`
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
3. Verify: `uv run just check`

### API

Generate API documentation for specific module:

```
/docs api core        # docs/api/core.md
/docs api store       # docs/api/store.md
```

Uses mkdocstrings directive:
```markdown
# Module Name

::: mlforge.module_name
```

## Guidelines

- **Accuracy over completeness** - Only document what exists
- **Working examples** - All code must be copy-pasteable
- **Explain WHY, not WHAT** - Code shows what, docs explain reasoning
