# Azure Data Factory

- Check dependency conditions and activity failure paths; a pipeline that continues after a failed prerequisite can publish partial or inconsistent data.
- Retries must be bounded and safe for the target operation. Verify timeout, retry interval, concurrency, and idempotency as a combined behavior.
- Parameterize linked services and datasets; keep secrets in approved secret stores and use managed identity where supported by the deployment design.
- Validate trigger schedule/time zone, tumbling-window dependencies, watermark state, and late-arrival handling against the stated SLA.
- Check integration runtime choice, network boundary, and identity configuration when they are present in the change; do not infer deployment settings that are absent.
- Ensure monitoring captures actionable activity failures without logging credentials or sensitive payloads.
