---
description: Automated release workflow - validate, changelog, merge to main
agent: releaser
---

Execute the release workflow for mlforge.

Arguments: $ARGUMENTS

## Usage

```
/release                    # Auto-detect version from branch
/release --dry-run          # Preview without executing
/release --skip-checks      # Skip validation (not recommended)
```

## Skills to Load

- **changelog**: Format for CHANGELOG.md entries
- **git-workflow**: Branch strategy and merge process
- **commit-conventions**: Commit message format

## Prerequisites

1. On a `release/X.Y.Z` branch
2. Working tree clean
3. All features in `roadmap/vX.Y.Z.md` complete
4. CI checks pass

## Workflow

```
PHASE 1: Validate -> CHECKPOINT 1
PHASE 2: Changelog -> CHECKPOINT 2
PHASE 3: Merge to Main -> CHECKPOINT 3
PHASE 4: Post-Release (optional)
```

---

## Phase 1: Validate

1. Verify on `release/*` branch:
   ```bash
   git branch --show-current
   ```
2. Check working tree clean:
   ```bash
   git status --porcelain
   ```
3. Run checks (unless `--skip-checks`):
   ```bash
   uv run just check
   ```
4. Review `roadmap/vX.Y.Z.md` for completion

**CHECKPOINT 1**: Display validation results. Ask to proceed.

---

## Phase 2: Changelog

1. Gather commits since last tag:
   ```bash
   git log $(git describe --tags --abbrev=0)..HEAD --oneline
   ```
2. Generate changelog entry using `changelog` skill
3. Prepend to CHANGELOG.md
4. Commit using `commit-conventions` skill:
   ```bash
   git commit -m "📝 docs: update changelog for vX.Y.Z"
   ```

**CHECKPOINT 2**: Display changelog preview. Ask to proceed.

---

## Phase 3: Merge to Main

Use `git-workflow` skill for merge process:

```bash
git checkout main
git pull origin main
git merge --no-ff release/X.Y.Z -m "merge: release/X.Y.Z into main"
git push origin main
```

CI handles version bumping and tagging automatically.

**CHECKPOINT 3**: Display merge result. Confirm complete.

---

## Phase 4: Post-Release (optional)

1. Verify CI workflows triggered (bump.yaml, publish)
2. Offer to create next release branch
3. Update roadmap status to "Released"

---

## Dry Run Mode

When `--dry-run` specified:
- Execute validation steps
- Generate changelog preview
- Show what would be merged
- Do NOT modify files or git state

---

## Error Recovery

| Error | Action |
|-------|--------|
| Validation fails | Fix issues, re-run `/release` |
| Merge conflict | Resolve manually, `git add`, `git commit`, re-run |
| Push rejected | `git pull --rebase`, resolve conflicts, retry |

---

## Notes

- CI handles version bumping and tagging (see AGENTS.md)
- Do NOT run `cz bump` manually
- Always verify on `release/*` branch before starting
