# SQL Query Performance

- Check predicates on indexed/partitioned columns for sargability; wrapping a column in a function can prevent pruning or index use depending on the engine.
- `SELECT *` reads and exposes unnecessary columns; report only when the changed query causes material scan, transfer, compatibility, or disclosure impact.
- Look for missing join/filter predicates, repeated scans, correlated or repeatedly evaluated subqueries, and unbounded result sets.
- Validate `GROUP BY` grain and aggregate semantics; grouping at the wrong key or mixing measures from different grains can silently misstate totals.
- Treat explicit `CROSS JOIN` and implicit Cartesian joins as high-risk when inputs are not intentionally bounded; verify row multiplication and downstream impact.
- Review window partition/order clauses for intended grain and deterministic tie handling; windows can require large sorts or state.
- `DISTINCT` can hide incorrect join cardinality and add expensive work; verify whether duplicates are invalid or meaningful before proposing removal.
- CTEs are not universally materialized or reused; base claims on the engine and execution plan rather than syntax alone.
- Prefer execution-plan and representative statistics evidence for performance findings.
