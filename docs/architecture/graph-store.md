# Graph store tiers

## Summary

There are two tiers of domain graph API inside a server:
- **Base**: imperative reads and writes over durable storage. It works without any query engine.
- **Queryable**: Base plus read-only Imp query execution.

Writes never use Imp.

## Guidance

### Base tier

It must work for single- and multi-corpus flat-file sessions with no cache:

| Area | Operations |
| --- | --- |
| Lifecycle | open, close, subscribe to change events |
| Corpora | list corpora, locate the owning corpus of a node, content root for a node |
| Nodes | get, upsert, merge properties, set body, delete |
| Relationships | Record CRUD, plus projection reads expanded from records |
| Model | Read and write each model file. Doc-owned files are passed through opaquely |
| Archive | Move between the live and archive trees |
| Iteration | List node ids, iterate relationship records |

The Base tier exposes no cache-shaped query methods and no raw SQL.

### Queryable tier

`query(graph, context?) → { columns, rows }`, read-only. See [querying.md](../model/querying.md#query-contract).

| Backend | When |
| --- | --- |
| **SQL lowering** | A query cache or SQL store is present. Compile the Imp graph to one SQL statement where practical. See [imp-integration.md](./imp-integration.md) |
| **Interpretation** | Flat-file only. Walk the Imp graph over rows scanned from the files. This is O(n), which is acceptable for tools |

Advertise which backends are available. A composed host usually:
- writes through to flat files;
- serves point reads, projection reads and inventory from the cache;
- runs queries as SQL against the cache.

### Collection operations on SQL results

When results come from the SQL path, express filtering, sorting, joins, grouping, limit and offset in the query itself. Don't do them in application code afterwards. Interpreting over flat files is exempt.

## See also

- [write-path.md](./write-path.md), [imp-integration.md](./imp-integration.md)
