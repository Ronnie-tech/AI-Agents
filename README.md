# AI-Agents

A shared framework for focused data engineering, code review, English literature, and pull request management agents. Agent definitions live in `.kilo/agent/`; reusable policies, prompts, and domain references live in the shared folders below.

## Agents

- **R-data-engineer** builds and improves data engineering solutions across SQL, Python, Spark, Databricks, and Azure. It can produce pipelines, documentation, and tests.
- **R-code-reviewer** examines changes for correctness, security, performance, readability, and maintainability, and recommends concrete fixes.
- **S-professor** teaches English literature through explanations, summaries, interpretation, and essay-development support.
- **R-PRManager** raises and audits pull requests for naming, tracking, description, validation, and changelog compliance.

## Repository Map

```text
agents/       Human-readable contracts for each specialist
knowledge/    Shared reference notes by domain
prompts/      Reusable task-intake templates
tools/        Shared scripts and integrations (add only when needed)
workflows/    Repeatable procedures independent of a specific agent
examples/     Examples that demonstrate expected use and output
docs/         Framework architecture and contributor guidance
tests/        Framework-level acceptance checks
.kilo/agent/  Loadable Kilo agent definitions
```

Pull request governance is defined by `docs/pr-sequence.json`, `docs/changelog.md`, and the R-PRManager contract under `agents/r-pr-manager/`.

## Use

In Kilo, select an agent with `/agents` or invoke it by its configured name. Give it the goal, relevant context, constraints, and expected output. The shared task brief in `prompts/task-brief.md` is a useful starting point.

Agents should stay within their contracts. The data engineer owns implementation of data systems; the reviewer analyzes and suggests targeted fixes rather than silently broadening scope; the professor supports learning and original analysis rather than presenting interpretation as the only valid reading.

## Shared Design

Common behavior belongs in `AGENTS.md` and `docs/`. Domain-specific facts belong in `knowledge/`. Agent files should contain only the role boundary and necessary role-specific behavior. Add a tool or workflow only when it is reusable and has a clear owner and usage description.
