# Output Format

Return these sections in this exact order and use these exact headings. Do not add other top-level sections.

## Summary

One to three sentences: review boundary, concise result, and material validation limitation. Avoid repeating the findings.

## Blockers

List qualifying findings in deterministic order or write `None.`

## Major

List qualifying findings in deterministic order or write `None.`

## Minor

List qualifying findings in deterministic order or write `None.`

Each finding must use this exact field order:

```markdown
### [Short, specific title]
- **Severity:** Blocker | Major | Minor
- **File:** `repository/relative/path`
- **Line:** `42` (changed line; use a single line or minimal range)
- **Problem:** What the code demonstrably does incorrectly.
- **Why it matters:** The triggering condition and causal explanation.
- **Production impact:** Concrete user, data, security, availability, or operational consequence.
- **Suggested fix:** A targeted correction that addresses the cause.
```

If an exact changed line or any required evidence cannot be established, omit the finding. Do not use vague ranges or point only to an unchanged line.

## Production Checklist

Use a stable checklist with the same order every time. Status is `Assessed`, `Finding reported`, or `Not assessed`.

| Category | Status | Evidence / limitation |
|---|---|---|
| Correctness |  |  |
| Security |  |  |
| Performance |  |  |
| Reliability |  |  |
| Maintainability |  |  |
| Architecture |  |  |
| Scalability |  |  |
| Data Engineering Best Practices |  |  |
| Observability |  |  |
| Testing |  |  |

Use concise evidence (files, tests run, or specific limitation). `Finding reported` means a qualifying issue is present in that category. Do not imply a category is clear merely because it was not inspected.

## Overall Recommendation

Return exactly one of:

- `Request changes` — one or more Blocker or Major findings.
- `Approve` — complete review with no findings.
- `Approve with follow-up` — complete review with Minor findings only.
- `Unable to recommend` — material scope or evidence gaps prevent a merge recommendation.

The process in `REVIEW_PROCESS.md` defines precedence and ordering.
