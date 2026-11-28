# MigratAgent

A design-first repository for an AI-assisted workflow that would help port legacy application logic to a FastAPI service.

**Status:** Architecture scaffold · **Stack:** Planned Python · FastAPI · LangGraph · Docker

## What it does

- Outlines analyst, architect, coder and tester responsibilities as separate stages.
- Provides source directories for API, agent graph, execution services and future tests.

## Getting started

Start with the [architecture](./docs/architecture.md) and the [repository layout](./src/migrat_agent/). The migration endpoint and package configuration are placeholders, so there is no runnable end-to-end migration at this stage.

## Project structure

- [`src/migrat_agent/agents/`](./src/migrat_agent/agents/) holds the planned agent modules.
- [`src/migrat_agent/graph/`](./src/migrat_agent/graph/) holds workflow and state scaffolding.
- [`tests/`](./tests/) reserves separate unit and integration suites.

## Documentation

- [Framework decision record](./docs/decisions/001-langgraph-framework.md)
- [Execution boundary decision record](./docs/decisions/002-sandboxed-execution.md)
- [Roadmap](./docs/roadmap.md)

## License

See [LICENSE](./LICENSE).
