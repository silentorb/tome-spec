# Core ontology

## Summary

The **core ontology** is a small set of relationship types and node ids that every Core Tome server provides, with fixed canonical ULIDs. Every session has it, whatever its corpora declare, so the most universal concepts mean the same thing and use the same ids in every corpus:

- **is-a**: one node is a kind of another node. This is the source of type identity.
- **Membership**: generic containment of nodes in a set.
- **Type** (reserved): the type of types.

## When to read this

- Typing a node, or asking what types a node has
- Choosing between is-a and membership for a new relationship
- Writing a corpus or tool that must interoperate with other corpora
- Implementing the registry merge in a server

## Requirements

### Canonical entries

#### is-a

| Part | Value |
| --- | --- |
| Relationship type id | `01TMEC0RE000000000000001SA` |
| Role 0 (index `a`, the **type**) | id `01TMEC0RE00000000001SAR000`, title "Instances" |
| Role 1 (index `b`, the **kind**) | id `01TMEC0RE00000000001SAR001`, title "Types" |
| Traits | `set` |

A relationship `(a, b)` of this type means **b is a kind of a**.

- It covers instancing ("this scene is a Scene") and subtyping ("Bosses is a Monster") alike. The model **doesn't distinguish** instances from subtypes: any node may have kinds and be a kind.
- The `set` trait applies: the type at index 0 is the set of its kinds. Rules for sets and type tables, including membership scalars, apply to is-a relationships. See [sets-and-type-tables.md](./sets-and-type-tables.md).
- is-a is used **only** for typing. Containment that isn't typing uses membership.

#### Membership

| Part | Value |
| --- | --- |
| Relationship type id | `01KXBNPNJDENZ9BXN5BYZ7JKPT` |
| Role 0 (index `a`, the **set**) | id `01M4PPCCVGECZKA75NXZ5Z8E9W`, title "Members" |
| Role 1 (index `b`, the **member**) | id `01M4PPCCVG47BV4XTX6Y5Q266Q`, title "Membership" |
| Traits | `set` |

Generic containment: a node is in a set without being a kind of it. Uses include the archive hub, ontology activation, and any collection that isn't a type.

#### Type (reserved)

| Part | Value |
| --- | --- |
| Node id | `01TMEC0RE0000000000000TYPE` |

The type of types: "X is-a Type" says X is a type. The id is **reserved**:
- No corpus may use it for another node.
- Servers **need not** materialize the node yet, and typing doesn't depend on it.

**Open gap.** A node is recognized as a type because something is-a it (see [Type identity](#type-identity)). A type that has no kinds yet is therefore not recognized, except through a type-table schema entry ([sets-and-type-tables.md](./sets-and-type-tables.md#type-tables)). "X is-a Type" is the intended future marker for such types. It isn't specified yet.

### Provision and precedence

- A server **must** provide the canonical relationship types in every session, whether or not any corpus declares them.
- The core definitions are loaded **before** any corpus model file or node-authored relationship type.
- **The core wins.** A corpus registry entry or relationship-type node whose id is a core id is ignored. Corpora **should not** declare core ids. Registered in [compatibility.md](../interface/compatibility.md).
- Implementations **may** attach Doc-owned hints (such as role label hints) to the core entries. The Core fields above are fixed.

### Type identity

- **A node's types** are the **transitive closure** over is-a: every node `t` with an is-a path from `t` down to the node. The walk **must** terminate on cycles. A cycle is not an error.
- This is the one canonical type query. Endpoint constraints, relationship rules and type filters use it. Other layers may define variations for their own use cases, for example "nearest types only".
- The first step of the walk (a node's **direct types**) is the union of:
  1. the nodes it is-a directly;
  2. the type tables whose active member scope selects it ([sets-and-type-tables.md](./sets-and-type-tables.md#predicate-scoped-type-tables));
  3. **(legacy)** the type tables it belongs to through a set-trait relationship type other than is-a, when that type table has a type-table schema entry or is an ontology role type table ([ontology.md](./ontology.md#node-authored-ontology)). Registered in [compatibility.md](../interface/compatibility.md).

  Later steps of the walk follow is-a only.
- **A node is a type** when some node is-a it directly, or when it has a type-table schema entry.

## Design rationale

- **Canonical ids for universal concepts.** Typing and containment appear in every corpus. Fixed ids let corpora mix in one session and let tools interoperate without configuration.
- **A dedicated typing relationship.** With typing on a generic membership type, every set (an archive, an activation container) looked like a type. A separate is-a keeps "is a kind of" apart from "is in".
- **No instance/subtype split.** One relation serves both, as in a prototype-style model. This avoids an artificial distinction that most corpora don't need.
- **is-a keeps the `set` trait.** A type is the set of its kinds, so set machinery (listing, membership scalars, adding and removing) applies unchanged.
- **The core is built in** rather than declared, so typing never depends on a corpus file. That removes the bootstrap gap where set membership had to come from `associations.json` before node-authored ontology could load.

## See also

- [ontology.md](./ontology.md)
- [sets-and-type-tables.md](./sets-and-type-tables.md)
- [corpora.md](./corpora.md#model-merge)
- [model-files/associations.md](../interface/model-files/associations.md#core-ids)
