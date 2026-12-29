# SQL Security

- Bind data values as parameters; do not concatenate untrusted input into SQL text. Identifiers require allowlists or safe engine-specific quoting because they often cannot be bound as values.
- Check dynamic filters, sort keys, table names, and stored procedure construction for injection paths from user-controlled values.
- Apply least-privilege identities and avoid embedding credentials in SQL, notebooks, pipeline definitions, or logs.
- Review authorization and tenant predicates at query boundaries; a missing predicate is a security defect only when access scope is established by evidence.
- Avoid returning or logging sensitive columns unnecessarily. Redact secret values in review output.
- Treat unsafe deserialization or external command execution adjacent to SQL pipelines as a data-flow issue, not merely a query concern.
