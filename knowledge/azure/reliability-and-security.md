# Azure Reliability and Security

- Use managed identity and least-privilege role assignments where supported; avoid long-lived keys in source, parameters, or output.
- Secret references must target the intended vault, secret, and identity. Do not disclose secret values found in code.
- Bound retries and timeouts; retry only transient failures and prevent duplicate writes through idempotency keys or transactional design.
- Verify partial-write and compensation behavior across multi-activity pipelines; a successful orchestration status must not mask failed data publication.
- Separate deployment identity from runtime identity and validate both in code/config when available.
- Report network, RBAC, or service availability concerns only when the repository evidence demonstrates a concrete misconfiguration or failure path.
