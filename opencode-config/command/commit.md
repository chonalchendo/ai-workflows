---
description: Commit changes with conventional commit format, optionally push or create PR
---

Commit changes using conventional commit format.

Arguments: $ARGUMENTS

## Usage

```
/commit                    # Stage and commit
/commit --push             # Also push after commit
/commit --pr               # Push and create PR (release/* to main only)
```

## Skills to Load

- **commit-conventions**: Emoji-type mappings and message format
- **git-workflow**: Branch strategy and merge process (for --pr)

## Workflow

### 1. Check Status

```bash
git status
git diff --stat
```

### 2. Stage Changes

Ask user which files to stage, or stage all:
```bash
git add <files>
# or
git add -A
```

### 3. Generate Commit Message

Use `commit-conventions` skill for format:
```
<emoji> <type>: <description>
```

Analyze staged changes and propose appropriate commit message.

### 4. Commit

```bash
git commit -m "<message>"
```

### 5. Push (if --push or --pr)

```bash
git push origin <branch>
```

### 6. Create PR (if --pr)

**Only from release/* branches to main.**

```bash
gh pr create --title "<title>" --body "$(cat <<'EOF'
## Summary
<bullet points>

## Changes
<files changed>

## Testing
<how tested>
EOF
)"
```

## Common Commit Types

| Emoji | Type | Use For |
|-------|------|---------|
| ✨ | feat | New feature |
| 🐛 | fix | Bug fix |
| ♻️ | refactor | Code restructuring |
| 📝 | docs | Documentation |
| ✅ | test | Tests |
| 🔧 | config | Configuration |

See `commit-conventions` skill for complete mapping.
