# Data Engineering Notes

Use these shared notes as checklists, not as substitutes for the target platform's documentation or the repository's established patterns.

## Design Review

- Define source, target, grain, keys, schema, and freshness expectations.
- Make retries safe; consider idempotency, checkpoints, late data, and replay.
- Validate nullability, uniqueness, referential expectations, and domain constraints where appropriate.
- Plan for schema changes, dead-letter or quarantine behavior, and actionable failure signals.
- Minimize credentials and sensitive-data exposure; use platform identity and secret management.
- Consider partitioning, file sizes, query plans, compute cost, and retention based on workload.
- Test transformations and failure cases with representative data; document what is not covered.

Choose only the concerns relevant to the task and make assumptions explicit.
