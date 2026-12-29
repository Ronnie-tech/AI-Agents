# PR Review Process

Validate the PR as it exists. Do not silently repair it during review.

## 1. Establish Evidence

- Identify GitHub PR number, base/head refs, branch, title, body, labels, state, and changed files when available.
- Read the sequence and changelog, then inspect repository branches and full PR history for duplicate, reused, skipped, or reserved tracking numbers.
- If GitHub or history is unavailable, mark the affected check as unverified and do not claim a pass.

## 2. Naming And Tracking

- Branch must match `^(feature|bugfix|refactor|docs|test|chore)/[0-9]{4}_[a-z0-9]+(?:-[a-z0-9]+)*$`.
- Title must match `^[type] #NNNN: Short description` with the same supported type and four-digit tracking number as the branch.
- Confirm tracker value is consistent with allocation and no other branch/PR uses the number. A committed tracker update on the PR branch must advance the sequence appropriately.
- Verify changelog entry is present on the PR branch, chronologically placed, and contains tracking number, actual GitHub PR number, branch, type, summary, date, and validation notes.
- Historical merged entries may be nonconforming; report them as legacy evidence, not as newly introduced defects.

## 3. Description And Change Quality

- Confirm all required description sections exist and contain meaningful, non-placeholder content.
- Check type label/title/branch semantics against the diff. A bug fix labeled feature or mixed unrelated work is a failure.
- Verify summary and changed-file claims against the diff; validate feature user need/behavior/outcome or bugfix bug/root cause/fix/impact.
- Check that validation is truthful and sufficiently specific, risk has a level and explanation, and review notes identify relevant attention areas.
- Assess correctness and test coverage for changed behavior when the diff and repository evidence are available. Do not certify code solely from well-formed metadata.

## 4. Report

- Put each unmet requirement in `Fail` with evidence.
- Put concrete, actionable corrections in `Required Fixes`.
- Use `Pass` only for verified checks; identify unavailable evidence rather than guessing.
- If the PR is fully compliant, output exactly `PR format is valid.` as required by `OUTPUT_FORMAT.md`.
- Never recommend merge while a required changelog update or material validation is missing.
- Review is read-only by default. Do not post a GitHub review/comment, edit metadata, push a fix, close, or merge the PR unless the user sees the exact proposed remote action and explicitly approves that operation.
