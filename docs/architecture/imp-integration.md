# Imp integration

## Summary

How a server runs Imp queries against its query cache, and how it evaluates ontology node filters. The query vocabulary itself is in [imp-query.md](../interface/imp-query.md).

## Guidance

### Lowering to SQL (relational cache)

| Imp concept | Cache mapping |
| --- | --- |
| Node collection | `nodes`, restricted to `is_archived = 0`. Promoted fields are columns. Other properties come from a `node_properties` subquery by key |
| `traverse` hop | Join `relationship_projections` on `source_node_id` and `type = '{association}:{direction}'`, then the target node |
| Edge property filter | Promoted projection column, or a `relationship_projection_properties` subquery |
| Merged node + edge bag | Rebuild the property maps from the promoted columns plus the key/value rows |
| Enum literal | Encode the label to its option index before binding (the same codec as cache sync) |
| `corpus` operator | Remove it from the graph before lowering, then add `corpus_id = ?` to the live-nodes base relation. `"all"` adds no filter |

- Build the packed projection type only at this boundary. Imp graphs keep `association` and `direction` separate.
- Rewrite every base `FROM nodes` to the live-only relation, so archived nodes never leak into results, even through hops.
- Prefer one compiled statement per query, executed on the cache. Compiling explicitly lets authorization and diagnostics see the SQL path.

### Interpreting (no cache)

Flat-file-only hosts walk the Imp graph with an interpreter, using row sources that scan node and relationship files. Operator semantics must match SQL lowering. Collection operations in memory are allowed on this path.

### Node-filter evaluation (ontology predicates)

Predicates hold Imp node-filter graphs ([ontology.md](../model/ontology.md#supported-node-filter-shapes)). The required shapes have simple evaluations:

| Shape | Evaluation |
| --- | --- |
| Boolean literal | constant |
| `hosts_projection(association, direction)` | `EXISTS` a live projection with `source_node_id = node` and that type |

Evaluate predicates for type-table membership, type identity and pickers. When a member scope's predicate can't be evaluated, raise the explicit error the model requires.

### Semantic path binding

To bind tokens:
1. build a **path ontology** from the merged relationship types (role ids → hops) and the table schemas (column keys per type);
2. resolve each token to a `traverse` / `project` sequence.

Build a minimal ontology for the hop at hand. Binding over a whole corpus can fail on unrelated columns whose endpoint types are unconstrained.

## See also

- [query-cache.md](./query-cache.md), [graph-store.md](./graph-store.md)
- `imp-spec`: pathing, semantic paths, collection transforms
