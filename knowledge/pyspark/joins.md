# PySpark Joins

- Verify key normalization, null semantics, type compatibility, and expected cardinality on both sides.
- A join on missing or weak keys can multiply rows; compare expected grain with source uniqueness guarantees and downstream aggregation.
- A join without a condition or with a tautological condition can create a Cartesian product. Report only when code establishes that outcome.
- Use left-semi/anti or existence checks when only membership is needed, if semantics match the request.
- Broadcast only a side known to fit executor memory under production growth; an unbounded or stale size assumption is unsafe.
- Test duplicate and null keys where they alter business results. Do not recommend deduplication without a deterministic survivor rule.
