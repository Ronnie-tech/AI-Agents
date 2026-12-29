# Framework Checks

There is no test runner or executable framework code yet. When one is introduced, add automated checks for:

- All three Kilo agent definitions having valid frontmatter and distinct contracts.
- A matching human-readable contract for each configured agent.
- Shared instructions remaining centralized rather than copied into each agent.
- Examples and workflows referencing existing agents and shared resources.

Until automated checks exist, manually compare the configured agent names with `agents/` and confirm each role has a single responsibility.
