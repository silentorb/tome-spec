# AGENTS Guide: Core Tome (language-neutral specs)

## Repository purpose

**tome-spec** holds the language-neutral specification for **Core Tome**: the graph data model, its storage, ontology, querying and access, and the server configuration and HTTP API for working with it.

**Doc Tome** (the documentation system and editor built on Core Tome) is named here but not specified. See [docs/model/overview.md](./docs/model/overview.md#core-tome-and-doc-tome) for the boundary.

## Scope boundary

| In scope | Out of scope |
| --- | --- |
| Concepts, data model, ontology, corpora, access, querying | Doc Tome: pages, table views, page blocks, body link semantics, computed properties, sequencing, static site, editor routes |
| Flat-file storage format and Core model files | Doc-owned model files (named only, so servers preserve them) |
| Server configuration, environment, Core HTTP routes | Implementation packages, languages, frameworks, build tooling |
| Server architecture guidance | Conformance fixtures and recorded outputs |

## Three parts

| Part | Path | Voice | Answers |
| --- | --- | --- | --- |
| **Model** | [`docs/model/`](./docs/model/) | Conceptual; must / should | What is a node, a relationship type, a corpus? What rules hold? |
| **Interface** | [`docs/interface/`](./docs/interface/) | Reference; must / should | Exactly which bytes, fields, config keys and HTTP shapes? |
| **Architecture** | [`docs/architecture/`](./docs/architecture/) | Advisory | How do servers usually put this together? |

The line between model and interface is fuzzy. Use this rule: a statement that would survive a change of file format or transport belongs in the **model**, and the concrete encoding belongs in the **interface**.

## Specs vs code (regen rule)

Specs here are authored and maintained by hand. Implementations must be able to regenerate their interfaces (types, parsers, route handlers) from these specs without redesigning the model.

When a spec and an implementation disagree, fix one of them explicitly. Don't leave them divergent. Implementations record their own known deviations in their own docs.

## Document routing

| If your task involves… | Read |
| --- | --- |
| Core Tome vs Doc Tome, glossary | [model/overview.md](./docs/model/overview.md) |
| Nodes, relationships, projections, enums, archive | [model/graph.md](./docs/model/graph.md) |
| Typing (is-a), canonical core ids, the built-in membership type | [model/core-ontology.md](./docs/model/core-ontology.md) |
| Relationship types, traits, predicates, patterns, member scopes | [model/ontology.md](./docs/model/ontology.md) |
| Sets, type tables, membership scalars, archive hub | [model/sets-and-type-tables.md](./docs/model/sets-and-type-tables.md) |
| Corpora, multi-corpus sessions, ownership, model merge | [model/corpora.md](./docs/model/corpora.md) |
| Identity, sessions, authorizers | [model/access.md](./docs/model/access.md) |
| Imp queries and search over Tome | [model/querying.md](./docs/model/querying.md) |
| Flat-file layout, node and relationship file formats | [interface/storage-format.md](./docs/interface/storage-format.md) |
| Model files (`associations.json`, `schema.json`, …) and the superset rule | [interface/model-files/](./docs/interface/model-files/README.md) |
| Server config file and environment variables | [interface/server-config.md](./docs/interface/server-config.md) |
| HTTP routes | [interface/web-api.md](./docs/interface/web-api.md) |
| Tome node types for Imp queries | [interface/imp-query.md](./docs/interface/imp-query.md) |
| Legacy (dual-supported) surfaces | [interface/compatibility.md](./docs/interface/compatibility.md) |
| Building a server: layering, cache, sync, writes, search | [architecture/](./docs/architecture/README.md) |
| Building a server in a new language: where to start | [architecture/porting-guide.md](./docs/architecture/porting-guide.md) |

## Working conventions

- Make focused changes only.
- **One-way dependency.** tome-spec must not mention or link to any implementation repository, implementation package, language-specific library, or any specific corpus. Implementations and corpora link here, never the reverse. Imp (`imp-spec`) is a peer specification and may be linked.
- **No Doc Tome specs.** Name a Doc Tome concept only to mark the boundary, for example "this file is Doc-owned and must be preserved".
- **Compatibility.** Changes to storage or configuration surfaces follow [interface/compatibility.md](./docs/interface/compatibility.md): dual-support by default, with a registry entry.
- Use the terms in the [glossary](./docs/model/overview.md#glossary). On-disk legacy names (`associations.json`, the field name `association`) are filenames and keys only. They aren't concept names.
