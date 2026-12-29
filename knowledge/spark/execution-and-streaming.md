# Spark Execution and Streaming

- Spark transformations are lazy; identify the action that triggers work and avoid counting an unexecuted transformation as a validated result.
- Repeated actions over the same lineage can repeat scans and computation unless a safe reusable materialization exists.
- Structured Streaming correctness depends on source offsets, checkpoint continuity, output mode, sink guarantees, and state semantics together.
- A checkpoint path must be stable and isolated per query; changing query identity or sharing a path can corrupt recovery expectations.
- Watermarks bound state and define late-data handling; check event-time column, delay, and downstream window semantics against the lateness contract.
- Exactly-once claims require end-to-end source/sink guarantees; do not infer them from checkpointing alone.
- Inspect plans or metrics when making claims about scans, exchanges, skew, or runtime bottlenecks.
