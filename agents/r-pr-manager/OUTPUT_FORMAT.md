# Output Format

Use one of the following two formats exactly, according to the requested operation.

## Raise Output

```markdown
## Branch
type/0001_short-description

## PR Title
[type] #0001: Short description

## PR Description
## Summary
One short paragraph describing what changed.

## Type
feature | bugfix | refactor | docs | test | chore

## Tracking
- Tracking Number: 0001
- GitHub PR: Pending or #N
- Branch: type/0001_short-description

## Why
Why this change is needed.

## What Changed
- Concrete change

## Validation
- Checks actually run and results

## Risk
- low | medium | high - explain production risk

## Review Notes
What reviewers should pay attention to.

## Changelog Update
- Updated `docs/changelog.md` on this branch.

## Changelog Update
## 0001 - type/0001_short-description

- **PR:** Pending or [#N](URL)
- **Type:** feature | bugfix | refactor | docs | test | chore
- **Summary:** Concise summary.
- **Branch:** `type/0001_short-description`
- **Validation:** Evidence-based notes.
- **Date:** YYYY-MM-DD
```

When a PR was actually raised, replace all pending values with the GitHub-assigned number and URL. Do not claim creation for prepared-only output.

## Review Output

If all required checks pass, output exactly:

```text
PR format is valid.
```

Otherwise output exactly:

```markdown
## PR Format Review

### Pass
- Verified requirement and evidence.

### Fail
- Failed requirement and evidence.

### Required Fixes
- Concrete correction required before approval.
```

Use `None.` under an empty section. Do not add unrequested top-level sections. If checks cannot be verified, list that limitation under `Fail`, not `Pass`.
