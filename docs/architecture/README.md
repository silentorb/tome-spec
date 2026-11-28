# Architecture guidance

These docs are **advisory**. They describe how a Core Tome server is usually put together, for people implementing one. Where something is visible from outside (bytes, HTTP, config), the [model](../model/) and [interface](../interface/) docs are authoritative, and these docs link to them.

| Doc | Covers |
| --- | --- |
| [overview.md](./overview.md) | Layering, component roles, where a Doc layer attaches |
| [query-cache.md](./query-cache.md) | The ephemeral query cache: tables, promoted columns, enum encoding |
| [sync.md](./sync.md) | Startup sync, readiness, change watching, observer wiring |
| [graph-store.md](./graph-store.md) | Base and Queryable graph store tiers |
| [write-path.md](./write-path.md) | Durable-first writes, archive moves, multi-corpus routing |
| [search.md](./search.md) | Searchers and full-text indexing |
| [imp-integration.md](./imp-integration.md) | Running Imp queries against a cache; node-filter evaluation |
| [porting-guide.md](./porting-guide.md) | Suggested build order for a new implementation |
