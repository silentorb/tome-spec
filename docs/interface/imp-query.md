# Imp query vocabulary

## Summary

What an Imp graph sent to a Core Tome query endpoint can contain: the standard Imp libraries plus Tome's node types, the node collection's columns, and how relationship hops are addressed. Model: [querying.md](../model/querying.md).

## Libraries

A Core server's query registry **must** load:

| Library id | Source |
| --- | --- |
| `imp.core` | `imp-spec` core graph model |
| `imp.collection.transforms` | `imp-spec` collection transforms (including the host-delegated `search`) |
| `imp.pathing` | `imp-spec` pathing (`traverse`, semantic paths) |
| `tome.corpus` | Tome: the `corpus` operator (below) |

The Tome node-filter type `hosts_projection` (below) is also part of the Tome vocabulary for ontology predicates.

## Node collection

The input collection is the session's **live nodes**: archived nodes are excluded, and the server **must** enforce this even if the graph doesn't ask for it.

| Column | Value |
| --- | --- |
| `id` | Node ULID |
| `title`, `alias`, `body`, `created_at`, `modified_at` | Promoted properties. `body` is the opaque markdown text |
| any other name | The node property with that key (JSON value), or null |

## Relationship hops (`traverse`)

| Input | Meaning |
| --- | --- |
| `association` | Relationship type ULID. The field name is legacy |
| `direction` | `0` or `1`: which projection to follow, `{type}:{direction}` |
| `edge_property`, `edge_equals` | Optional: keep only the projections whose property equals the value |

- `association` and `direction` **must** stay separate values. A packed `ULID:dir` string **must** be rejected.
- Enum literals (in `edge_equals`, or in comparisons on enum columns) are **labels**. A server that stores indices translates them.
- Hop results merge the target node's columns with the relationship's properties.

## Semantic path tokens

When paths are bound semantically (`imp-spec` semantic paths), a Tome server resolves tokens like this:
- a **relational role id**, globally, to `association` + `direction` (+ the next type, if the endpoint is constrained);
- within the current type: table-schema **column keys** (relation columns resolve to their `association` + `endpoint`) and the promoted node fields.

Role titles are never tokens. A token that is both a property and a relation within one type is an error.

## `corpus` (library `tome.corpus`)

| Port | Type | Notes |
| --- | --- | --- |
| in `collection` | collection | — |
| in `id` | string | A corpus id, `"page"` (the corpus owning `context.pageNodeId`; the default), or `"all"` |
| out `collection` | collection | The input restricted to nodes owned by that corpus |

- A query may resolve to **at most one** corpus. Conflicting `corpus` operators are an error.
- `"page"` without a `pageNodeId`, or with a node that no corpus owns, is an error.

## `hosts_projection` (node filter)

| Input | Meaning |
| --- | --- |
| `association` | Relationship type ULID |
| `direction` | `0` or `1` |
| output `value` | Boolean: true when the node is the **source** of at least one live projection `{association}:{direction}` |

It is used in ontology **predicates**. See [ontology.md](../model/ontology.md#supported-node-filter-shapes).

## Search

The `search` collection transform is **host-delegated**: the server forwards it to the searcher bound to `context.searchRole` (`title` or `content`, default `content`). See [querying.md](../model/querying.md#search).
