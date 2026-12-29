# Python Performance

- Establish the repeated work or data volume before claiming a bottleneck; avoid micro-optimization findings without production consequence.
- Look for nested scans, repeated serialization, per-row remote calls, and repeated computation inside loops.
- Bound concurrency and queues; unbounded task creation can exhaust memory, sockets, or downstream capacity.
- Prefer streaming or bounded batches for large inputs rather than materializing all records.
- In Spark applications, avoid driver-side collection and Python row loops; use distributed expressions and transformations.
- Profile or inspect representative workloads before recommending caching, parallelism, or algorithm replacement.
