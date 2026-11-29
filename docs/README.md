# Documentation

Everything under `docs/` is written **primarily for AI agents**: stable, high-level knowledge, so that agents don't have to re-analyze an implementation for the basics on every task. The docs should stay easy for humans to read and edit.

## Layout

| Path | Role |
| --- | --- |
| [`model/`](./model/) | Conceptual model of Core Tome |
| [`interface/`](./interface/) | Reference for files, configuration and HTTP |
| [`architecture/`](./architecture/) | Advisory guidance for server implementers |
| [`authoring.md`](./authoring.md) | Template and rules for writing specs |

## Registry

| Part | Doc | Covers |
| --- | --- | --- |
| Model | [overview.md](./model/overview.md) | Core vs Doc Tome; glossary |
| Model | [graph.md](./model/graph.md) | Nodes, relationships, projections, enums, archive |
| Model | [core-ontology.md](./model/core-ontology.md) | Built-in is-a and membership types, canonical ids, type identity |
| Model | [ontology.md](./model/ontology.md) | Relationship types, traits, predicates, patterns |
| Model | [sets-and-type-tables.md](./model/sets-and-type-tables.md) | Sets, type tables, membership |
| Model | [corpora.md](./model/corpora.md) | Corpora and multi-corpus sessions |
| Model | [access.md](./model/access.md) | Identity and authorization |
| Model | [querying.md](./model/querying.md) | Imp queries and search |
| Interface | [storage-format.md](./interface/storage-format.md) | Flat-file content root |
| Interface | [model-files/](./interface/model-files/README.md) | Core model files and the superset rule |
| Interface | [server-config.md](./interface/server-config.md) | Server config and environment |
| Interface | [web-api.md](./interface/web-api.md) | Core HTTP API |
| Interface | [imp-query.md](./interface/imp-query.md) | Tome vocabulary for Imp queries |
| Interface | [compatibility.md](./interface/compatibility.md) | Dual-support policy and legacy registry |
| Architecture | [README.md](./architecture/README.md) | Index of architecture guidance |
