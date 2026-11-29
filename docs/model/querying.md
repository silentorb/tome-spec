# Querying

## Summary

Core Tome reads are expressed as **Imp graphs**: language-neutral DAGs of collection operators, defined in `imp-spec`. A query runs against the session's live graph and returns a table: `{ columns, rows }`. Queries are **read-only**, and writes use dedicated operations. **Search** is a capability the host provides, which queries can call.

## When to read this

- Writing or running queries over a Tome session
- Path hops over relationships
- Search behavior

Tome's node types and hop parameters: [imp-query.md](../interface/imp-query.md). HTTP: [web-api.md](../interface/web-api.md#post-apinodesquery).

## Requirements

### Query contract

`query(graph, context?) → { columns: string[], rows: object[] }`

- `graph` is an Imp graph built from the Imp core, collection transform and pathing libraries, plus the Tome vocabulary in [imp-query.md](../interface/imp-query.md).
- `context` may carry:
  - `pageNodeId`: the node a query is relative to;
  - `parameters`: Imp parameter values;
  - `allowedTypeIds`: restrict to nodes whose types ([core-ontology.md](./core-ontology.md#type-identity)) include one of these;
  - `searchRole`: `title` or `content`.
- Queries **must not** mutate anything. Imp has no mutation operators, and none may be added for Tome.
- Queries see **live** nodes only. Archived nodes and relationships are excluded.
- Every query request goes through the authorizer's **query** decision. See [access.md](./access.md).

### What a query sees

| Collection | Rows |
| --- | --- |
| Nodes | One row per live node. Columns: `id`, the promoted properties `title`, `alias`, `body`, `created_at`, `modified_at`, and any other property by key. `body` is the opaque markdown text |
| Relationship hops | Projections, addressed by **relationship type id + direction (0/1)**, or by **role id** |

- Query graphs keep the relationship type id and direction as **separate values**. The packed form `{type}:{dir}` is a storage and cache concern only.
- **Enum literals** in queries use labels, the same as on disk. A server that encodes enums internally **must** translate the literals.

### Semantic paths

A path can be written as a sequence of **tokens** that a server binds to hops and columns:
- role ids, which resolve globally;
- relation column keys of a type table;
- property names of the current type.

Role **titles** are not tokens. Binding fails if a token is ambiguous within a type. See `imp-spec` semantic paths.

### Corpus scoping

The Tome `corpus` operator restricts a node collection to one corpus. The corpus is given as an id, as `"page"` (the corpus that owns `context.pageNodeId`), or as `"all"`. One query may resolve to at most one corpus.

### Search

- **Search** ranks or filters nodes by text. It's provided by a host-configured **searcher**, and Imp graphs reach it through the `search` operator.
- There are two **roles**:
  - `title`: a precise filter plus relevance order over titles and aliases;
  - `content`: a weighted ranking over indexed text.
  - The same searcher may serve both roles.
- With no searcher bound for a role, a non-empty search returns no results, and the server reports that search is unavailable for that role.
- An **empty** query string is a browse (titles in order), not a search.

## Design rationale

- **Imp as the read language.** One portable query form works for every backend: a SQL cache, a graph database, or a plain file scan. Servers don't have to mirror a long list of special read methods.
- **Read-only queries with imperative writes.** Writes need ownership routing, dual-writes and validation (see [corpora.md](./corpora.md)), and a declarative query language doesn't express those safely.

## See also

- [imp-query.md](../interface/imp-query.md)
- [ontology.md](./ontology.md): predicates use Imp node filters
- `imp-spec`: graph model, collection transforms, pathing, semantic paths
