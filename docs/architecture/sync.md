# Sync

## Summary

Derived stores (the query cache and search sinks) follow the durable stores through a **sync fabric**:
- an observer graph, wired **once at startup**;
- that graph carries **sync signals** from sources to sinks.

A cold **full** sync builds everything. After that, **incremental** signals come from the server's own writes and from external changes, such as file edits or git checkouts.

## Guidance

### Two configuration layers

| Layer | Role |
| --- | --- |
| `dataStores` | Store instances and their settings ([server-config.md](../interface/server-config.md)) |
| `sync.graph` | An Imp graph saying **who observes whom**. Its nodes reference store ids only, never store settings |

- The sync graph installs observers at boot. It doesn't perform sync and isn't re-run on each change.
- The graph must be a DAG. Unknown node types, and incompatible port pairings, fail at boot.
- When `sync.graph` is omitted, each flatfile store observes into the query store through content-tree watching.

Built-in observer node types:

| Type | Ports | Steady-state trigger |
| --- | --- | --- |
| `tome.sync.store` (`storeId`) | `observeIn`, `observeOut` | `observeOut`: file changes under that corpus's content tree |
| `tome.sync.gitWatch` (`storeId`) | `observeOut` | The resolved commit of that corpus's git `HEAD` changes |

Pick **one** watch form per corpus. With git watch, persist the last synced commit (for example in cache `meta` as `git_watch_commit:<storeId>`), record a baseline after the full sync, and turn each later tip change into a diff of the paths that changed.

### Sync signal

```
SyncSignal = { source, scope, preview? }
scope = full | content | incremental { nodes: created/modified/deleted ids, relationships: created/modified/deleted ids }
```

- `full` is used for cold start and for changes the server can't classify.
- `content` is used for model and config file changes.
- `incremental` carries six id sets.
- `preview` carries snapshots of the written nodes and relationships, and is attached only to the server's own writes, so sinks can apply them without re-reading disk.
- **Fan-in.** When several sources feed one sink, a `full` refresh aggregates all of them. Don't clear the sink between sources.
- Sinks must not echo a session's own writes back to it as external changes.

### Startup and readiness

1. Open the stores and wire the observers.
2. Start the services. HTTP may listen right away.
3. Run the full sync. Report its progress through `phase`, `progress`, `current`, `total` and `message`. Until it finishes, gated routes answer `503 cache_syncing` (see [web-api.md](../interface/web-api.md#readiness)).
4. Mark ready, then start watching.

For speed, a host may skip the full rebuild when the cache's freshness markers (content mtimes, schema version, enum fingerprint) show it's already current.

### Writes

A write persists to the durable store and fans the same signal (with `preview`) out to the sinks. The two may run in parallel. See [write-path.md](./write-path.md).

## See also

- [query-cache.md](./query-cache.md), [search.md](./search.md)
- `imp-spec`: graph model used by `sync.graph`
