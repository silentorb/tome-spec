# Query cache

## Summary

The query cache is an **ephemeral**, denormalized copy of the session graph, used for indexed reads and Imp-to-SQL execution. It's built from the durable stores and can be deleted at any time. This doc describes the relational layout used by SQLite-backed servers.

## Guidance

### What it holds

| Ephemeral (may live in the cache) | Never in the cache as the only copy |
| --- | --- |
| Nodes, projections, properties, corpus catalog, full-text indexes, expression indexes, identity sessions, diagnostics | Accounts, credentials, identity-provider bindings, any node or relationship |

Deleting the cache and reopening **must** lose no durable data.

### Tables (SQLite layout, cache schema version 18)

| Table | Columns / role |
| --- | --- |
| `meta` | `key`, `value`: the schema version (`schema_version`), the enum configuration fingerprint (`enum_config_fingerprint`), content freshness markers, git-watch tips (`git_watch_commit:<storeId>`) |
| `nodes` | `id`, the promoted `title`, `alias`, `body`, `created_at`, `modified_at`, plus `is_archived` (recomputed on sync) and `corpus_id` (the owning corpus) |
| `node_properties` | `node_id`, `key`, `value` (JSON-encoded): every property that isn't promoted |
| `corpora` | `id`, `access`, `workspace_json`: the session corpus catalog |
| `relationship_records` | `id` (`{a}:{b}:{type}`), `node_a`, `node_b`, `composite_type`, and the promoted `ordinal`, `order`, `priority` |
| `relationship_projections` | `id` (`{source}:{type}:{target}`), `record_id`, `source_node_id`, `target_node_id`, `type` (`{typeId}:{0\|1}`), and the same promoted columns |
| `relationship_record_properties`, `relationship_projection_properties` | Key/value rows for the non-promoted relationship properties |

Indexes worth having:
- projections on `(source_node_id, type, ordinal, id)` and `(target_node_id, type)`;
- the `key` column of each properties table;
- archived nodes;
- live `modified_at`;
- `corpus_id`.

### Rules

- **Promoted vs EAV.** Frequently read fields are columns, and everything else goes in key/value rows. Readers reassemble a property map for callers. Don't add JSON-blob columns to hold structured maps.
- **Enum encoding.** Enum-valued relationship properties are stored as **0-based indices** into the enum's `options`, and decoded on read. Store an `enum_config_fingerprint` in `meta`, and rebuild the relationship rows when option order changes.
- **Live only.** Sync expands the **live** relationship tree only. Archived relationship files are not loaded. Archive-hub memberships stay live, so `is_archived` can be recomputed.
- **Projections.** Each registered relationship becomes two projection rows. A relationship whose type isn't registered becomes one defensive `{type}:0` row.
- **Schema version.** Record the cache's schema version in `meta`. On a mismatch, either migrate in place or rebuild. Rebuilding from the durable stores is always correct.

### Compatibility note

The cache isn't a Core interface: it isn't specified for clients and lives outside the content root. Servers that share one cache file, or that compare cache contents across implementations, should match this layout exactly.

## See also

- [sync.md](./sync.md), [imp-integration.md](./imp-integration.md)
- [graph.md](../model/graph.md#enum-properties)
