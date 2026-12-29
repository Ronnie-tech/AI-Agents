# PySpark Shuffle Review

- Joins, aggregations, distinct operations, and repartitioning can cause network shuffle; tie a concern to the actual operation and data scale.
- Check whether join keys or grouping keys are skewed; a few heavy keys can dominate task time and memory.
- Avoid repeated wide transformations when a shared intermediate is explicitly and safely reused; cache is not automatically beneficial.
- Prefer built-in Spark SQL expressions over Python UDFs when equivalent semantics exist, because Python execution can add serialization and optimization boundaries.
- Validate partition counts against workload and cluster capacity; neither one partition per input file nor a fixed large count is universally correct.
- Do not claim a shuffle is avoidable or a broadcast is safe without sizes, plan evidence, or bounded-input guarantees.
