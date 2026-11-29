# Ontology

## Summary

A corpus's **ontology** is its semantic configuration:
- **relationship types**, each with two relational roles, traits and endpoint constraints;
- **predicates**: reusable node selection filters, written as Imp graphs;
- **patterns**, which attach traits to relationship types;
- **member scopes**, which bind a type table to a predicate.

Every session starts from the built-in [core ontology](./core-ontology.md) (is-a, membership). Further relationship types come from `associations.json` and may also be authored as nodes. The ontology is compiled into a runtime of **predicates** and **patterns**.

## When to read this

- Defining or interpreting relationship types and roles
- Using traits (`set`, `ordered`, `symmetric`)
- Authoring ontology as nodes (relationship-type, predicate and member-scope nodes)
- Merging ontologies across corpora

File formats: [model-files/associations.md](../interface/model-files/associations.md), [model-files/ontology.md](../interface/model-files/ontology.md).

## Requirements

### Relationship types

A relationship type has:

| Part | Rule |
| --- | --- |
| **Id** | ULID. Opaque: never derived from role titles |
| **Roles** | **Exactly two**, index-aligned with tuple positions `a` (0) and `b` (1) |
| **Role ids** | Two globally unique ULIDs, one per role. A role id names a side of a relationship anywhere in the session, so a query can hop "by role" without knowing the type and index |
| **Role titles** | Display labels, one per role. Labels are never machine identity |
| **Traits** | Optional set of trait keys, each optionally with configuration. Keys are unique per type |
| **Endpoints** | Optional: for each index, the type whose kinds may occupy that position. A node qualifies when the type is among its types ([core-ontology.md](./core-ontology.md#type-identity)), so kinds of subtypes qualify too |

When a type omits role ids, implementations **must** derive them deterministically from the type id (see [model-files/associations.md](../interface/model-files/associations.md#role-id-bridging)) so every reader agrees on them.

### Traits

| Trait | Meaning |
| --- | --- |
| `set` | Containment. The node at index 0 is the **set**, and the node at index 1 is a **member**. See [sets-and-type-tables.md](./sets-and-type-tables.md) |
| `ordered` | Members of a `set` relationship type have an order. The sequence key on the relationship properties defaults to `order` |
| `symmetric` | Both orders mean the same thing. See [graph.md](./graph.md#symmetric-types) |

Trait keys are compared after normalization: trim, lowercase, and `-` → `_`. Unknown trait keys **must** be preserved and may be ignored.

### Runtime: predicates and patterns

The ontology compiles into a runtime with two kinds of entry:

| Entry | Holds |
| --- | --- |
| **Predicate** | Relationship-kind identity and display metadata (id, role titles), plus an optional **node filter**: an Imp graph `node → boolean`. **Predicates carry no traits** |
| **Pattern** | A match scope plus what attaches to it: traits, endpoint constraints, link hints |

- Each relationship type compiles to one predicate (same id) and one pattern that matches that predicate id.
- Trait questions ("is this type a set?") are answered by **matching patterns** for the predicate id, not by reading the predicate.
- Today a pattern matches on a predicate id, and optionally an endpoint index. Richer matching (type pairs, instances) is reserved.

### Node-authored ontology

A corpus may author ontology as nodes as well as (or instead of) `associations.json`. `ontology.json` names the **type tables** whose instances (is-a kinds) play each ontology role:

| Ontology role | Instances are… | Carries (node property) |
| --- | --- | --- |
| `ontology` | Ontology instances, the containers that activate other entries | — |
| `relationshipType` | Relationship-type definitions | `relationshipType`: an object shaped like an `associations.json` entry. **The node id is the relationship type id** |
| `predicate` | Selection filters | `predicate`: a raw Imp graph (node filter) |
| `memberScope` | Bindings of a type table to a predicate | `memberScope`: `{ typeTableId, predicateId }` |
| `authorizationModel`, `authorizationPolicy`, `idpBinding` | Access entries. See [access.md](./access.md) | — |

**Activation.** An instance is **active** only when all of these hold:
1. It is-a its role's type table directly. **(Legacy)** set-trait membership of another type into the type table also counts. Registered in [compatibility.md](../interface/compatibility.md).
2. It is a member of **at least one ontology instance**, through a set-trait relationship type other than is-a (normally core membership). Being in an ontology instance is containment, not typing.
3. It carries a valid payload property.

Ontology instances are themselves the instances (is-a kinds, or legacy members) of the `ontology` type table.

Instances with incomplete or unparseable payloads are inactive. They are skipped, not treated as errors.

**Member scope failures are errors.** If a member scope is active but its predicate has no evaluable filter, operations on that hub **must fail explicitly**. They must not return an empty list or fall back to set membership.

### Merge order

1. Start from the [core ontology](./core-ontology.md#provision-and-precedence).
2. Load `associations.json` over it.
3. Overlay active relationship-type nodes. **The node wins** on the same id.
4. Re-apply the core entries. **The core wins** on a core id.
5. Compile the merged registry into predicates and patterns.
6. Overlay active predicate nodes. **The node wins** on the same predicate id.
7. In a multi-corpus session, **union** each corpus's contributions. See [corpora.md](./corpora.md#model-merge).

When moving a type from `associations.json` to a node, keep its ULID and role ids, so existing relationships stay valid.

Typing and activation need no corpus-declared set type: is-a and membership are always present in the core.

### Invalidation

The compiled runtime **must** be rebuilt when any of these change:
- `associations.json` or `ontology.json`;
- is-a or set membership in an ontology type table, or membership in an ontology instance;
- a `relationshipType`, `predicate` or `memberScope` property on an ontology node.

### Supported node-filter shapes

A predicate's Imp graph is evaluated as a node filter. Servers **must** support at least these shapes:

| Shape | Selects |
| --- | --- |
| Boolean literal | All nodes or none |
| `hosts_projection` | Nodes that are the **source** of at least one projection `{relationshipTypeId}:{direction}` |

`hosts_projection` is defined in [imp-query.md](../interface/imp-query.md).

## Design rationale

- **Meaning in configuration, not code.** Traits and roles let one generic engine serve any domain.
- **Traits on patterns, not predicates.** Identity stays separate from behavior, which makes room for context-specific patterns later.
- **The node wins on the same id**, so a corpus can move its ontology into its graph step by step without renumbering anything.
- **Ontology is optional depth.** A server that only understands relationship types and traits is still a valid Core server. Predicates and member scopes deepen interpretation.

## See also

- [core-ontology.md](./core-ontology.md)
- [sets-and-type-tables.md](./sets-and-type-tables.md)
- [model-files/associations.md](../interface/model-files/associations.md), [model-files/ontology.md](../interface/model-files/ontology.md)
- [querying.md](./querying.md)
