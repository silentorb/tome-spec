# Write path

## Summary

Writes are **durable-first**: validate against the model, persist to the owning corpus's files, then signal the derived sinks. Ownership routing, cross-corpus dual-writes and archive moves all live in the domain layer, above the store.

## Guidance

### Pipeline

1. **Authorize.** Ask the authorizer for the modification decision, with the operation's family. See [access.md](../model/access.md#authorizer).
2. **Resolve.** Resolve the relationship type and endpoint from the caller's projection type. Reject unknown types. Check endpoint constraints and readonly corpora.
3. **Route.** Use the routing map to find the owning corpus or corpora. See [corpora.md](../model/corpora.md#ownership-and-routing).
4. **Persist.** Write the files in the [storage format](../interface/storage-format.md). Cross-corpus relationships are written to both corpora.
5. **Publish.** Send an incremental signal with a `preview` to the sinks. See [sync.md](./sync.md).

### Operations

| Operation | Effects |
| --- | --- |
| Create node | Mint a ULID, then write `data/nodes/{shard}/{id}.md` in the target corpus |
| Set property / body / title | Rewrite the node file, preserving unknown frontmatter keys and their order |
| Link | Orient the tuple so the caller's node is at the projection's index. Write the relationship file. Reject duplicates (same `(a, b, type)`). For `ordered` set types, assign an `order` |
| Unlink | Delete the relationship file (both copies if it crosses corpora). For set membership removal, find **any** set-trait relationship joining the pair |
| Set relationship property | Rewrite the relationship file. Store enum values as labels |
| Archive | Move the node file to `archive/nodes/`, move its other relationships to `archive/relationships/`, then add the archive-hub membership in the live tree |
| Unarchive | Reverse the archive moves. Relationships whose other endpoint is still archived stay archived |
| Delete | Remove the node file and every relationship that touches it |
| Model file write | Rewrite the owning corpus's model file, preserving unknown fields (the [superset rule](../interface/model-files/README.md#superset-rule)) |

Protected nodes refuse archive and delete. Readonly corpora refuse every write.

### Byte stability

Git diffs are the main way people review a corpus, so writers should be byte-stable:
- keep key order and formatting when nothing changed;
- use the serialization rules in [storage-format.md](../interface/storage-format.md) and the model-file docs.

Servers in different languages that write the same corpus should produce identical bytes for the same logical content, so their writes don't cause churn. Pay particular attention to YAML scalar quoting, JSON number formatting and key order.

## See also

- [sync.md](./sync.md), [graph-store.md](./graph-store.md)
