# Sets and type tables

## Summary

A **set** is a node that contains other nodes through relationships whose type has the `set` trait. A **type table** is a set used as a type: its members are its **instances**, and its column definitions say which scalars each membership carries. The corpus's **archive hub** is also a set.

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
- A corpus may define several set-trait relationship types, for example a plain one and an `ordered` one. Which one applies to a given set is a modeling choice. A server **must not** assume one fixed membership type.
- When a set has to be resolved to a single set-trait type (to add a member), a server **should** use explicit caller context first. With no context, it uses the corpus's sole plain set-trait type, then its sole set-trait type of any kind. If neither is unique, it **must** fail.
- When **removing** a membership, a server **must** delete whichever set-trait relationship connects that member and set, even if it isn't the type the caller assumed.
- Membership is many-to-many at the data level. Cardinality limits are not enforced by storage.

### Ordered sets

With the `ordered` trait, each membership carries a sequence value in the relationship property `order` (the default key). A server **should** assign an `order` when adding a member that has none.

### Type tables

A node is a **type table** when either:
1. it has an entry in `table-schemas.json`; or
2. (legacy heuristic) it has members through a set-trait relationship type.

For an instance of a type table:

| Data | Lives on |
| --- | --- |
| Scalar column values (`text`, `select`, `number`, …) | The **membership relationship**'s properties, keyed by column `key` |
| Structured columns declared with `storage: "node"` | The **instance node**'s properties |
| Relation columns | The instance's own relationships of the column's relationship type and endpoint |

The column definitions are in [model-files/table-schemas.md](../interface/model-files/table-schemas.md).

- **Type identity.** A node's types are the type tables it belongs to.
- **Relation columns** of an instance are scoped by the instance's membership in that type table.
- For a relation column with `endpoint` *e*, relationships **must** be authored with the column's host at index *e*, which is normally index 0. Values are read from the host's outgoing projections `{type}:{e}`.

### Predicate-scoped type tables

An active **member scope** (see [ontology.md](./ontology.md#node-authored-ontology)) changes what membership means for one type table:

| Concern | Rule |
| --- | --- |
| Membership | The **predicate selects** the members. Set-trait relationships do **not** make a node a member |
| Type identity | The type table is one of a node's types exactly when the predicate selects that node |
| Adding a member | **Must** satisfy the predicate in the same operation, for example by writing the relationship the predicate tests for |
| Removing a member | **Must** break the predicate's condition, not just a set relationship |
| Scalars | A set-trait relationship may still exist only to **carry scalars**. It is written when the first scalar is set |
| Broken scope | If the predicate can't be evaluated, operations **fail explicitly**. A healthy predicate that matches nothing gives an empty list |

### Archive hub

Each corpus's archive hub (`archiveNodeId`) is a set. Archiving makes a node a member through a set-trait relationship. That membership relationship stays live, so archive state can always be recomputed. See [graph.md](./graph.md#archive).

## Design rationale

- **Set semantics are a trait, not a slug.** Each corpus chooses its own membership types, and Core finds sets by trait.
- **Scalars on the membership edge.** A node can belong to several type tables, each with its own columns, without its properties colliding.
- **Archive is just another set**, so there's one membership mechanism and no special query paths.

## See also

- [ontology.md](./ontology.md)
- [model-files/table-schemas.md](../interface/model-files/table-schemas.md)
- [graph.md](./graph.md)
