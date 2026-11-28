# Graph: nodes and relationships

## Summary

The Core Tome graph is made of **nodes** and **relationships**. A relationship is an **ordered pair** of nodes plus a **relationship type**. The type's two **relational roles** give each position its meaning. Every relationship can be read from either end as a **projection**.

## When to read this

- Modeling or validating graph data
- Interpreting relationship direction
- Handling archive state, enum properties or identifiers

Exact file encodings are in [storage-format.md](../interface/storage-format.md).

## Requirements

### Identifiers

- Node ids, relationship type ids and role ids **must** be canonical **uppercase 26-character ULIDs** in Crockford Base32: `[0-9A-HJKMNP-TV-Z]{26}`.
- Ids **must** be compared as exact strings, with no case folding or normalization.
- A node's id is permanent. Renaming changes the `title` property, not the id.

### Nodes

- A node has an **id**, a **property map**, and a **body**.
- **Properties** are JSON-compatible values (string, number, boolean, null, array, object). There is no fixed property schema.
  - `title` is the conventional display name, and `alias` is a conventional alternate name.
  - Type tables may declare structured columns that are stored on the node. See [sets-and-type-tables.md](./sets-and-type-tables.md).
- The **body** is markdown text. **Core treats the body as opaque text**: it stores, returns and searches it, but doesn't interpret links or structure. How a body is interpreted (link forms, backlinks, embedded blocks) is Doc-owned.
- A node belongs to exactly one corpus. See [corpora.md](./corpora.md).

### Relationships

A relationship is the tuple `(a, b, type, properties)`.

- `a` and `b` are node ids at **tuple positions 0 and 1**. The positions have **no inherent source/target meaning**. Each position's meaning comes from the relationship type: role 0 describes the node at `a`, and role 1 the node at `b`.
- The authored order **must** be preserved exactly. Endpoints **must not** be sorted, and no direction flag is stored.
- **Identity** is the ordered triple `(a, b, type)`. The same two nodes may be linked by several types, or by one type in both orders, and each is a separate relationship.
- `properties` is a JSON-compatible map (may be empty). Type-table scalars live here. See [sets-and-type-tables.md](./sets-and-type-tables.md).
- Every relationship type defines **exactly two roles**. Single-endpoint (unidirectional) types are forbidden, so every relationship can be read from both ends.
- A relationship whose type isn't registered is invalid input, and a server **must** reject it on write. Such files may still exist on disk, for example after a type is removed. Readers **must** tolerate them: they may expose them with only the projection `{type}:0`, and they carry no role meaning.

### Projections

A **projection** is a directed reading of a relationship:

| Projection | Reads as | Projection type |
| --- | --- | --- |
| Endpoint 0 | node at `a` → node at `b` | `{relationshipTypeId}:0` |
| Endpoint 1 | node at `b` → node at `a` | `{relationshipTypeId}:1` |

- Each relationship has exactly two projections.
- A projection's id **must** be `{sourceId}:{projectionType}:{targetId}`.
- "Outgoing relationships of node X of projection type T" means the projections with source X and type T. The label for that list is the **title of role `T`'s endpoint index**.
- The Core HTTP API names relationship kinds by projection type (`ULID:0` / `ULID:1`) wherever a direction matters.

### Symmetric types

A type with the `symmetric` trait has the same meaning in both orders. Tuple order is still stored, but readers **must** treat `(a, b)` and `(b, a)` of a symmetric type as the same logical link. Symmetry **must not** be inferred from equal role titles.

### Enum properties

An **enum** is declared in `schema.json` (see [model-files/schema.md](../interface/model-files/schema.md)) as an ordered list of option labels.

- A property whose key matches an enum id holds one of that enum's option **labels**.
- The **order of `options` is the canonical sort order** of the enum.
- Stored files **must** hold labels, never indices. Caches may encode labels as indices internally.
- Changing the option order changes sort order and invalidates any index-encoded cache.

### Archive

Archiving soft-hides a node without deleting it.

- Each corpus names an **archive hub** node (`archiveNodeId` in its corpus metadata). A node is **archived** when it is a member of its corpus's archive hub.
- Archiving a node:
  - moves its file into the archive tree;
  - moves every other relationship touching it into the archive tree;
  - adds a set membership relationship from the archive hub to the node.
- Unarchiving reverses these steps. A relationship whose other endpoint is still archived stays archived.
- Archived relationships are kept in storage, but they are **excluded** from live reads, queries, search and graph export.
- **Protected nodes** (`protectedNodeIds` in corpus metadata) **must not** be archived or deleted.

### Deletion

Deleting a node removes its file and every relationship that touches it. Protected nodes can't be deleted.

## Design rationale

- **Ordered tuple + roles, with no direction flag.** One stored record holds both directions, and the two roles name them. Sorting endpoints or storing a direction would duplicate information that the type already carries.
- **Projection ids are deterministic**, so caches and clients can address a directed edge without a lookup.
- **Labels on disk, indices only in caches.** Files stay readable and diff-friendly, and caches stay compact and sortable.

## See also

- [ontology.md](./ontology.md): relationship types, roles, traits
- [sets-and-type-tables.md](./sets-and-type-tables.md): membership and the archive hub
- [storage-format.md](../interface/storage-format.md): on-disk encoding
