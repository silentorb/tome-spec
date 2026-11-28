# Architecture overview

## Summary

A Core Tome server has a stack of layers. **Durable stores** (flat-file corpora) are the source of truth. An **ephemeral query cache** is derived from them. **Domain services** apply graph rules on top. A **sync fabric** keeps derived stores current. A **host** wires these together from configuration and starts **service modules** such as HTTP.

## Guidance

### Layers

```
   service modules (HTTP, …)            ← protocol adapters; optional
            │
   host (config → wiring → start)
            │
   domain services                       ← graph rules: ownership, ontology, archive, validation
     │                │
 durable stores   query store            ← flat-file corpora (truth) │ cache or queryable store (derived)
     └── sync fabric ──┘                 ← observers: durable → derived (and → search sinks)
```

| Layer | Role | Notes |
| --- | --- | --- |
| **Durable store** | Reads and writes the [storage format](../interface/storage-format.md). Owns change watching for its tree | One per corpus. A composite fronts several. See [write-path.md](./write-path.md) |
| **Query store** | Answers Imp queries and indexed reads | Usually an ephemeral cache ([query-cache.md](./query-cache.md)). Could be a queryable source-of-truth database |
| **Sync fabric** | Applies change signals from durable sources to derived sinks | Wired once at startup. See [sync.md](./sync.md) |
| **Domain services** | Enforce [model](../model/) rules for reads and writes | Graph store tiers: [graph-store.md](./graph-store.md) |
| **Host** | Parses [server config](../interface/server-config.md), opens stores, wires sync, picks the authorizer, starts services | Loads components by kind. It should not hard-depend on any particular store or service |
| **Service module** | Exposes services over a protocol, such as the [Core HTTP API](../interface/web-api.md) | Zero or more |

### Principles

- **Keep the core embeddable.** The domain and store layers should not depend on any web framework or async runtime, so that desktop or CLI hosts can embed them. Only service modules depend on transport libraries.
- **Durable first.** Every derived structure (cache, search index, sessions) must be rebuildable from the durable stores. Never put durable data in a cache.
- **Load components by kind.** The host maps config `module`/`export` identifiers to components, so new store or service kinds don't need host changes.
- **Ontology is optional depth.** A server can boot with relationship types and traits alone. Predicate and member-scope evaluation can come later, as long as the server fails explicitly where the model requires it.
- **Don't block the request loop.** Long cache queries should run off the main request path (a worker thread, a connection pool, or an async driver) so that health checks and small requests keep responding.

### Where a Doc layer attaches

A Doc layer (an editor, a site generator) sits **beside** the Core service modules. It uses the domain services and the query store, and adds its own routes and files. Keep Doc concerns (page assembly, table windows, presentation) out of the domain and store layers, and never put Doc payloads on Core routes.

## See also

- [porting-guide.md](./porting-guide.md)
- [model/overview.md](../model/overview.md#core-tome-and-doc-tome)
