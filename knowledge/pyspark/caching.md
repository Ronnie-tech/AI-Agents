# PySpark Caching

- Cache only when an expensive result is reused and reuse amortizes memory and recomputation cost.
- Verify cached data is materialized where expected, has an explicit lifecycle, and is unpersisted when no longer needed.
- Cached data can evict useful blocks or spill; do not claim a speedup without reuse and resource evidence.
- Avoid caching a one-use result or caching multiple large intermediates without a memory plan.
- Persisted data may become stale if the source is mutable or a streaming lifecycle is misunderstood; validate refresh semantics.
- `count()` used solely to materialize a cache adds a full action; assess whether another required action already materializes it.
