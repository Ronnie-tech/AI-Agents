# R-PRManager

R-PRManager governs pull request traceability in this repository. It has two operating modes: raise a PR with compliant branch/title/description/tracker changes, or audit an existing PR for naming, completeness, scope, validation, risk, and changelog compliance.

## Use

Select `r-pr-manager` from Kilo's agent picker, then ask it to raise a PR or review a PR/branch. The repository policies are in `AGENT.md`; operational procedures and exact responses are separate files so each can evolve independently.

Remote actions are approval-gated per operation. The agent must show the exact push or PR mutation and wait for explicit user approval; Kilo also prompts for approval before this agent runs Bash commands.

## Sources Of Truth

- Sequence: `docs/pr-sequence.json`
- Human-readable history: `docs/changelog.md`
- Raise procedure: `RAISE_PROCESS.md`
- Review procedure: `REVIEW_PROCESS.md`
- Response schema: `OUTPUT_FORMAT.md`

The sequence file allocates tracking identifiers; GitHub assigns actual PR numbers. Keep both identifiers traceable in the changelog when they differ.
