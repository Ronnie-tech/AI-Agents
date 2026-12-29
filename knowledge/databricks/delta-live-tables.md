# Delta Live Tables

- Validate declared dependencies and table/view names against the pipeline graph; hidden side effects or undeclared reads can break lineage and refresh behavior.
- Expectations must match data-quality policy: `warn`, `drop`, and `fail` have materially different data-loss and availability outcomes.
- Check that dropped or failed records are observable and that metrics expose expectation violations at useful granularity.
- Review streaming/table mode, keys, and CDC sequencing together; late or out-of-order events must not silently replace newer state.
- Do not assume pipeline-managed retries make arbitrary external side effects safe; keep transformations deterministic and writes within supported pipeline semantics.
- Validate development/production target isolation, storage/catalog configuration, and permissions from deployed configuration when available.
