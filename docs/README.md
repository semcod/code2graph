# Documentation Index — semcod/code2graph

Documentation index required by the `wellmanifest/docs` standard for `semcod/code2graph`.

## Core References

- [Project README](../README.md) — installation and quickstart examples.
- [Error Catalog](../errors/README.md) — `wellmanifest/logs` consumer error catalog and runbook registration rule.
- [Changelog](../CHANGELOG.md) — release history.
- [TODO](../TODO.md) — project notes and open items.

## Package Surface

- `code2graph/models.py` — language-agnostic static analysis data models (`FlowNode`, `FlowEdge`, `DataFlow`, `Mutation`, `ModuleInfo`, `ClassInfo`, `FunctionInfo`, `AnalysisResult`, `Pattern`, `CodeSmell`).
- `code2graph/query.py` — `GraphQuery` in-memory query abstraction over `AnalysisResult`.
