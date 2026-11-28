# Porting guide

## Summary

A suggested order for building a Core Tome server in a new language. Each phase produces something testable and builds on the one before.

## Guidance

### Phases

| # | Build | Spec to read | Done when |
| --- | --- | --- | --- |
| 1 | **Flat-file reader**: node files, relationship paths and JSON, Core model files, the role-id bridge, multi-corpus union with its conflict checks | [storage-format.md](../interface/storage-format.md), [model-files/](../interface/model-files/README.md), [corpora.md](../model/corpora.md) | Every file in a corpus parses, and unknown fields survive a read |
| 2 | **Query cache**: full rebuild, projections, enum index encoding, archive flags, corpus catalog | [query-cache.md](./query-cache.md), [graph.md](../model/graph.md) | Cache rows are deterministic for a given corpus |
| 3 | **Session + config**: v1/v2 config, environment variables, readiness | [server-config.md](../interface/server-config.md), [sync.md](./sync.md) | A server opens from config and reports readiness |
| 4 | **Metadata routes**: health, me, corpora, schema, type tables, relationship types, full graph | [web-api.md](../interface/web-api.md) | The responses match the spec |
| 5 | **Writer**: byte-stable node and relationship serialization, ownership routing, dual-write, readonly refusal | [write-path.md](./write-path.md) | Writing then reading round-trips, and bytes are stable |
| 6 | **Write routes and incremental sync**: create, properties, delete, archive, connections, previews, change watching (files, then git) | [web-api.md](../interface/web-api.md#writes), [sync.md](./sync.md) | External edits and the server's own writes both reach the cache, and its own writes aren't echoed back |
| 7 | **Queries**: Imp registry, SQL lowering or interpreter, `corpus`, enum literals, search roles | [imp-query.md](../interface/imp-query.md), [imp-integration.md](./imp-integration.md), [search.md](./search.md) | `POST /api/nodes/query` and search work |
| 8 | **Ontology depth**: node-authored types, predicates, member scopes | [ontology.md](../model/ontology.md), [sets-and-type-tables.md](../model/sets-and-type-tables.md) | Predicate-scoped typing is correct |
| 9 | **Access**: sessions, authorizers, user corpora, identity-provider bindings | [access.md](../model/access.md) | Deny-by-default holds, and allow is explicit |

### Testing against another implementation

When a reference implementation exists, compare against it instead of only reading the spec:
- record its HTTP responses and cache contents for a set of small fixture corpora, then compare yours with them;
- sort any arrays whose order comes from filesystem enumeration before comparing;
- check cross-writes: each implementation should read what the other writes, byte for byte;
- when a comparison shows the spec is silent or ambiguous, fix the spec.

### Scope reminders

- Implement **Core only**. Leave out Doc Tome routes such as page assembly, table windows, views, quick links and user settings.
- Keep the domain and store layers free of web-framework dependencies. See [overview.md](./overview.md#principles).
