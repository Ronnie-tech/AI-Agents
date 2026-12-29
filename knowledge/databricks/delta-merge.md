# Databricks Delta MERGE

- Ensure the source has at most one intended row per target key; multiple source matches can fail or produce ambiguous update behavior depending on runtime and operation.
- Match on the complete business key and include tenant or scope keys when the data contract requires them.
- Put update/delete conditions in the appropriate `ON` or `WHEN` clause; an overly broad match can update unrelated target rows.
- Define insert/update behavior for nulls, deletes, and late records explicitly; CDC sequence/version rules must prevent stale events from overwriting newer state.
- Make reruns safe. Source deduplication and ordering must be deterministic, and retries must not duplicate effects.
- Validate schema evolution policy separately from merge logic; implicit evolution can admit unexpected columns or incompatible types.
- Test duplicate keys, out-of-order events, deletes, and reruns with representative edge cases.
