# Core Tome overview

## Summary

Core Tome is a **property graph for git-tracked corpora**:
- Nodes and typed relationships are stored as plain text files.
- An **ontology** gives relationship types their meaning.
- A server opens one or more corpora into a session and keeps an ephemeral query cache.
- The server exposes reads, writes and Imp queries, gated by identity and authorization.

## When to read this

Read this first. Use it to learn the vocabulary, or to decide whether a concept belongs to Core Tome or to Doc Tome.

## Core Tome and Doc Tome

| Layer | Owns | Specified here? |
| --- | --- | --- |
| **Core Tome** | Graph data, its meaning (ontology), storage, corpora, querying, access, server config and the Core HTTP API | **Yes** |
| **Doc Tome** | Documentation and editing over the graph: pages and page assembly, body link semantics, table views and presentation, page blocks, computed properties, sequencing, static-site publishing, editor-only routes | **No.** Named only |

Rules for the boundary:

- **Core is self-sufficient.** A Core server must work with no Doc layer present.
- **Doc builds on Core and doesn't redefine it.** A Doc layer may add files, fields and routes, but must not change the meaning of anything Core defines.
- **Core preserves what it doesn't own.** Doc-owned files and fields in a corpus must survive a Core server's reads and writes unchanged. See the [superset rule](../interface/model-files/README.md#superset-rule).
- **Separate routes.** Refined documentation payloads (assembled pages, editor documents) belong on Doc routes, never on Core routes.

## Glossary

| Term | Meaning |
| --- | --- |
| **Node** | An entity in the graph. It has a ULID id, a property map, and a markdown body. See [graph.md](./graph.md) |
| **Property** | A key/value pair on a node or relationship. Values are JSON-compatible |
| **Relationship** | One link between two nodes: an ordered pair `(a, b)`, a relationship type, and properties |
| **Relationship type** | A registry entry that defines a kind of relationship. It has a ULID, exactly two relational roles, optional traits and optional endpoint constraints. See [ontology.md](./ontology.md) |
| **Relational role** | One of the two sides of a relationship type. It has a global ULID (**role id**) and a display **title**. "Relationship role" is a synonym, and "role" is fine in context |
| **Projection** | A directed reading of a relationship from one endpoint, identified as `{relationshipTypeId}:{0\|1}` |
| **Trait** | A flag or configuration attached to a relationship type (`set`, `ordered`, `symmetric`) that changes how relationships of that type behave |
| **Set** | A node that contains member nodes through relationships whose type has the `set` trait. See [sets-and-type-tables.md](./sets-and-type-tables.md) |
| **is-a** | The core relationship type that says one node is a kind of another (instance or subtype alike). The source of type identity. See [core-ontology.md](./core-ontology.md) |
| **Core ontology** | The relationship types and ids every server provides, with canonical ULIDs: is-a, membership, and the reserved Type node |
| **Type table** | A type whose kinds are its instances, and whose columns define the scalars stored on each is-a relationship |
| **Ontology** | The semantic configuration of a corpus: relationship types, traits, predicates, patterns and member scopes. Preferred over "schema" for modeling prose |
| **Schema** | Narrow, structural uses only: `schema.json` enums, and the query cache's schema version |
| **Corpus** | One content root: its own nodes, relationships and model files. Sessions may combine several. See [corpora.md](./corpora.md) |
| **Design corpus / user corpus** | A corpus of domain content vs a corpus of identity content (accounts, permissions) |
| **Session** | (1) A server's open set of corpora plus its query cache. (2) An authenticated identity session. Context makes clear which |
| **Principal** | The identity a request acts as: an account node id, or anonymous |
| **Authorizer** | The single policy that allows or denies queries and modifications. See [access.md](./access.md) |
| **Imp** | The language-neutral DAG format used for queries. See [querying.md](./querying.md) |
| **Durable / ephemeral** | Durable data lives in the corpus text files. Ephemeral data (the query cache, search indexes, sessions) can be deleted and rebuilt without losing anything |

On-disk legacy names: the relationship-type registry file is `associations.json`, with top-level key `associations`, and some model-file fields are named `association`. These are filenames and keys only. Don't use "association" as a concept name.

## Design rationale

- **Text is the source of truth.** Corpora live in git, so storage is diffable files and every cache can be thrown away.
- **Ontology-first.** Meaning lives in configuration (relationship types, traits, predicates), not in hard-coded slugs, so Core Tome stays domain-agnostic.
- **Separating Core from Doc** lets other servers, tools and presentation layers share one graph model without carrying an editor.

## See also

- [graph.md](./graph.md), [ontology.md](./ontology.md), [corpora.md](./corpora.md)
- [Interface reference](../interface/)
