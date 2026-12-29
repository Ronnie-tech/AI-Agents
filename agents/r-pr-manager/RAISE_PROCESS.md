# PR Raise Process

Follow these steps in order. Distinguish preparing a PR from actually creating it; repository mutations require an explicit user request.

## 1. Classify And Inspect

- Determine the change type from the diff: new behavior `feature`, defect correction `bugfix`, internal cleanup `refactor`, documentation-only `docs`, test-only `test`, or maintenance/tooling/dependency work `chore`.
- If multiple types are materially mixed, recommend splitting the change. If type is ambiguous, ask for the minimum missing detail.
- Inspect base branch, changed files, commit history, and any supplied issue/PR context. Do not invent linked context.

## 2. Allocate Tracking Number

- Read `docs/pr-sequence.json`; it must contain a non-negative integer `latest_number`.
- Inspect all local and remote branches plus open, merged, and closed PR history for numbers and in-flight reservations. Check the changelog as a consistency signal.
- If tracker and history conflict or tracker freshness is uncertain, stop and report evidence; do not guess.
- Select `latest_number + 1`, formatted as exactly four digits. Detect concurrent reservations immediately before branch/PR creation. If another branch or PR reserves it, stop and resolve the conflict without reuse or silent skipping.
- Update `latest_number` to the allocated number on the PR branch. Never decrement it or recycle a number.

## 3. Name Branch And Title

- Branch: `type/NNNN_short-description`; the type is supported, description lowercase and meaningful, hyphens separate words, underscore separates number from description.
- Title: `[type] #NNNN: Short description`.
- Keep title wording readable and consistent with the actual diff. Do not use GitHub's eventual PR number in place of the tracking number.

## 4. Prepare Description And Changelog

Include exactly these description sections: `Summary`, `Type`, `Tracking`, `Why`, `What Changed`, `Validation`, `Risk`, `Review Notes`, `Changelog Update`.

The changelog entry is appended chronologically to `docs/changelog.md` and includes tracking number, actual GitHub PR number when assigned, branch, type, concise summary, date, and evidence-based validation notes. Before GitHub assigns the actual PR number, use a clearly marked pending value in the draft, then replace it with the assigned number in the same PR branch before the PR is considered compliant.

For bugfixes, state bug, root cause, fix, and impact if not merged. For features, state user need, behavior added, and expected outcome.

## 5. Validate And Execute

- Verify tracker JSON, branch/title patterns, required description headings, actual type against the diff, chronological changelog entry, and clean scope.
- For a preparation-only request, provide the ready-to-use materials without mutating Git/GitHub.
- For an explicit raise request, prepare the branch, tracker/changelog, commit, title, and full description locally as authorized. Before the first push, show the target remote/repository, branch, commit range, and diff summary; require a separate explicit approval for that push. Before creating the PR, show the exact title, base/head, and complete description; require a separate explicit approval for PR creation. Before any later push or PR edit, show the exact update and require fresh approval. Record GitHub's actual PR number after creation, then prepare the changelog and description update; obtain separate approval before pushing or editing those updates. Verify remote consistency after every approved operation.
- If an operation fails, report the exact completed state and do not claim the PR was raised.
