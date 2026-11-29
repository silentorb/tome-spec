# Sets and type tables

## Summary

A **set** is a node that contains other nodes through relationships whose type has the `set` trait. A **type table** is a type, a node that other nodes are **is-a** ([core-ontology.md](./core-ontology.md)): its kinds are its **instances**, and its column definitions say which scalars each is-a relationship carries. is-a has the `set` trait, so a type table is also a set. The corpus's **archive hub** is a set through core **membership**, not a type.

## When to read this

- Membership: listing a set's members, or the sets a node belongs to
- Type identity: what types a node has
- Where type-table scalars are stored
- Predicate-scoped type tables

## Requirements

### Set relationships

- In a `set`-trait relationship, **the set is at index 0 (`a`) and the member at index 1 (`b`)**.
  - The set → member projection is `{type}:0`.
  - The member → set projection is `{type}:1`.
- The core ontology provides two set-trait types: **is-a** for typing and **membership** for containment. A corpus may define more, for example an `ordered` one. Which one applies to a given set is a modeling choice. A server **must not** assume one fixed membership type.
- When a set has to be resolved to a single set-trait type (to add a member), a server **should** use explicit caller context first. With no context:
  1. a node with a type-table schema entry, or named as an ontology role type table, resolves to **is-a**;
  2. any other set resolves to **core membership**.
- When **removing** a membership, a server **must** delete whichever set-trait relationship connects that member and set, even if it isn't the type the caller assumed.
- Membership is many-to-many at the data level. Cardinality limits are not enforced by storage.

### Ordered sets

With the `ordered` trait, each membership carries a sequence value in the relationship property `order` (the default key). A server **should** assign an `order` when adding a member that has none.

### Type tables

A node is a **type table** when either:
1. it has an entry in `table-schemas.json`; or
2. some node is-a it directly.

Having members through another set-trait type (membership, an ordered collection) doesn't make a node a type. It is a set, nothing more.

For an instance of a type table:

| Data | Lives on |
| --- | --- |
| Scalar column values (`text`, `select`, `number`, …) | The **is-a relationship**'s properties, keyed by column `key`. **(Legacy)** in an unmigrated corpus, the set-trait relationship that types the instance (see [core-ontology.md](./core-ontology.md#type-identity)) |
| Structured columns declared with `storage: "node"` | The **instance node**'s properties |
| Relation columns | The instance's own relationships of the column's relationship type and endpoint |

The column definitions are in [model-files/table-schemas.md](../interface/model-files/table-schemas.md).

- **Type identity.** A node's types are the transitive closure over is-a, defined in [core-ontology.md](./core-ontology.md#type-identity). Type tables are the common case of a direct type.
- **Relation columns** of an instance are scoped by the instance's direct is-a to that type table.
- For a relation column with `endpoint` *e*, relationships **must** be authored with the column's host at index *e*, which is normally index 0. Values are read from the host's outgoing projections `{type}:{e}`.

### Predicate-scoped type tables

An active **member scope** (see [ontology.md](./ontology.md#node-authored-ontology)) changes what membership means for one type table:

| Concern | Rule |
| --- | --- |
| Membership | The **predicate selects** the members. is-a and other set-trait relationships do **not** make a node a member |
| Type identity | The type table is one of a node's types exactly when the predicate selects that node |
| Adding a member | **Must** satisfy the predicate in the same operation, for example by writing the relationship the predicate tests for |
| Removing a member | **Must** break the predicate's condition, not just a set relationship |
| Scalars | An is-a relationship may still exist only to **carry scalars**. It is written when the first scalar is set |
| Broken scope | If the predicate can't be evaluated, operations **fail explicitly**. A healthy predicate that matches nothing gives an empty list |

### Archive hub

Each corpus's archive hub (`archiveNodeId`) is a set. Archiving makes a node a member through a set-trait relationship other than is-a, normally core membership. That membership relationship stays live, so archive state can always be recomputed. See [graph.md](./graph.md#archive).

## Design rationale

- **Set semantics are a trait, not a slug.** Core finds sets by trait. The core ontology fixes the two universal set types (is-a, membership), and corpora may add their own.
- **Typing is separate from containment.** Only is-a makes a node a type, so archives and other collections don't masquerade as types.
- **Scalars on the membership edge.** A node can belong to several type tables, each with its own columns, without its properties colliding.
- **Archive is just another set**, so there's one membership mechanism and no special query paths.

## See also

- [core-ontology.md](./core-ontology.md)
- [ontology.md](./ontology.md)
- [model-files/table-schemas.md](../interface/model-files/table-schemas.md)
- [graph.md](./graph.md)
