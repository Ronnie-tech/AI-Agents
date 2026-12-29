# Databricks Optimization

- Use table layout, clustering, file compaction, and statistics based on observed query patterns and supported platform features.
- `OPTIMIZE`/compaction has compute and write cost; flag frequent or broad use only with evidence that it causes material cost, contention, or latency.
- Small files can increase metadata and task overhead; oversized files can reduce parallelism. Confirm from write settings or measured file distribution.
- Avoid repeated `count()`, `toPandas()`, or `collect()` in production paths when they trigger full scans or move unbounded data to the driver.
- `display()` is notebook-oriented and can trigger execution or expose data; assess its actual production execution context and sensitivity.
- Broadcast joins, cache, and repartitioning require bounded size/reuse and workload evidence; recommendations are not universal.
- Compare runtime metrics and query plans under representative data before asserting an optimization.
