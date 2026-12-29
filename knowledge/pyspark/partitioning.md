# PySpark Partitioning

- `repartition` redistributes data and typically shuffles; use only when the resulting distribution benefits a known next stage or output layout.
- `coalesce` reduces partitions with limited movement and can create uneven, overloaded tasks; it does not generally increase parallelism.
- Check partition keys for skew and whether partitioning aligns with filters, joins, and write behavior.
- Too many tiny output partitions can create small files and scheduling overhead; too few can create oversized files and bottlenecks.
- Avoid partitioning storage by high-cardinality or sensitive values without a concrete query and governance rationale.
- Validate final output partition behavior from the actual write path; upstream partition count alone does not prove file layout.
