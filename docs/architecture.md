# Framework Architecture

## Separation of Responsibilities

- `.kilo/agent/` contains runtime-loadable Kilo agent definitions.
- `agents/` contains readable role contracts for maintainers and collaborators.
- `AGENTS.md` defines behavior shared by every agent.
- `knowledge/` contains domain references; put cross-domain conventions in `docs/` instead.
- `prompts/` contains reusable user-facing task templates, not duplicated agent policies.
- `tools/` is for reusable executable utilities. Document prerequisites and safe use when adding one.
- `workflows/` is for repeatable multi-step procedures that are useful across projects.
- `examples/` demonstrates expected inputs and outputs; use synthetic or authorized material.
- `tests/` checks framework structure and agent contract quality rather than a particular user's project.
- `docs/pr-sequence.json` and `docs/changelog.md` are the authoritative PR sequence and human-readable change history; R-PRManager owns their update procedure.

## Change Guidelines

Keep one clear job per agent. If a behavior applies to all agents, update `AGENTS.md`; if it is factual domain guidance, update the relevant knowledge file. Keep each runtime definition focused on its role and point it to shared references instead of copying common rules.

Do not add dependencies, credentials, real personal data, or platform-specific assumptions without a concrete need. Validate agent frontmatter and ensure each definition has a matching contract when changing the roster.
