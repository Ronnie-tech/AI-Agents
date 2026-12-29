# Python Security

- Never commit credentials, tokens, connection strings, or private keys. Redact values in review output and logs.
- Pass untrusted data as SQL parameters; string formatting is unsafe for values. Allowlist dynamic identifiers and validate at the boundary.
- Avoid `eval`, `exec`, unsafe YAML loaders, and pickle on untrusted input; deserialization can execute code or instantiate dangerous objects.
- Avoid shell strings with untrusted input. Prefer argument arrays with shell interpretation disabled and validate each argument's allowed form.
- Do not log raw request payloads or dataframes when they may contain PII, secrets, or regulated fields.
- Validate authorization and tenant scope before data access; parsing or type validation alone does not establish permission.
- Report only data flows and inputs demonstrated in the changed code or repository context.
