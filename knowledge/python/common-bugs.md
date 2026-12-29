# Common Python Bugs

- Mutable defaults (`[]`, `{}`, or mutable instances) persist across calls and can leak state between records or requests.
- `except Exception`/bare catches can suppress cancellation, programming errors, and failed writes; verify the failure is surfaced or deliberately recovered.
- Resource acquisition without guaranteed close can exhaust file descriptors, connections, or executor capacity on error paths.
- Late-bound closures and loop-variable capture can make callbacks use the final iteration's value.
- Shared mutable objects across threads can race even when individual operations appear simple.
- `is` compares identity, not value; flag it only where value semantics are required and the compared object is not a singleton.
- A generator may be consumed once; inspect whether multiple consumers assume it is reusable.
