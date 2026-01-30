---
description: "Commit changes with conventional commit format"
---

/cw:commit $ARGUMENTS

Commit changes using conventional commit format.

## Usage

```
/cw:commit                    # Stage and commit
/cw:commit --push             # Also push after commit
/cw:commit --pr               # Push and create PR
```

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

Use conventional commit format:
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
| 💥 | boom | Breaking change |
| 🚑️ | hotfix | Critical fix |
| 🔀 | merge | Branch merge |
