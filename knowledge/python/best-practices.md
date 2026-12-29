# Python Best Practices

- Check that type contracts match actual values at boundaries; annotations alone do not validate runtime input.
- Use accurate annotations for public interfaces and return values when they prevent ambiguous contracts; do not report annotation style alone.
- Look for mutable default arguments, shared mutable state, and mutation of caller-owned objects.
- Ensure files, sockets, cursors, and sessions have deterministic cleanup with context managers or `finally` blocks.
- Catch the narrowest expected exception. Broad catches must preserve failure visibility and must not convert failed work into success.
- Use structured, actionable logging without credentials, tokens, or unnecessary PII; avoid logging the same exception at every layer.
- Verify concurrent code protects shared state and that retryable operations are safe to repeat.
- Identify dead or duplicated paths only when they create a concrete correctness or maintenance risk; do not report style-only issues.
