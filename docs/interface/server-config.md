# Server configuration

## Summary

A Core Tome server is configured by a **server config file** plus **environment variables**. Server config is *environmental*: it covers which stores to open, how they sync, the authorizer, and which services to start. Corpus content and corpus metadata live in each corpus's `model/` directory, never here.

Model: [corpora.md](../model/corpora.md), [access.md](../model/access.md). Guidance: [architecture/sync.md](../architecture/sync.md).

## File location

The config file path comes from `TOME_SERVER_CONFIG`. When it is unset, the server uses its built-in default: one flatfile corpus at `TOME_CONTENT_PATH`, a query cache at `TOME_DB_PATH`, and the HTTP service.

## Version 2 (preferred)

```json
{
  "version": 2,
  "dataStores": {
    "main": {
      "module": "tome-flatfile",
      "export": "createFlatfileModule",
      "options": { "contentPath": "/abs/path/content", "access": "readwrite" }
    },
    "cache": {
      "module": "tome-sqlite",
      "export": "createSqliteModule",
      "options": { "dbPath": "/abs/path/session.sqlite" }
    }
  },
  "sync": { "queryStoreId": "cache" },
  "userCorpora": [{ "id": "identity", "contentPath": "/abs/path/users/content" }],
  "authorization": { "implementationId": "deny-everything" },
  "services": [
    { "id": "http", "module": "tome-http", "export": "createTomeHttpService", "options": { "port": 3847 } }
  ]
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `version` | yes | A positive integer: `1` or `2` |
| `dataStores` | yes (or legacy `store` + `cache`) | A map from store id to a **module entry** |
| `sync` | no | `queryStoreId` (the store that answers queries) and an optional `graph` (an observer wiring Imp graph; see [architecture/sync.md](../architecture/sync.md)) |
| `userCorpora` | no | `[{ id, contentPath, access? }]`: user corpora, opened alongside the design corpora |
| `authorization` | no | See [Authorization](#authorization). If omitted, the server uses **deny-everything** |
| `services` | yes | An array of module entries to start. It may be empty, in which case the server warns and stays up |

### Module entry

`{ "module": string, "export": string, "options": object }`. In `services` and legacy `store`/`cache`, the entry also has an `id`. In `dataStores`, the id is the map key.

`module` + `export` together name a **component kind**. The values are stable identifiers, and each implementation maps them to its own components. Well-known kinds:

| `module` | `export` | Kind | Options |
| --- | --- | --- | --- |
| `tome-flatfile` | `createFlatfileModule` | Flatfile corpus (durable store) | `contentPath` (defaults to `TOME_CONTENT_PATH`), `access` (`readwrite` default, or `readonly`), or `corpora: [{ id, contentPath, access? }]` for several corpora in one entry |
| `tome-sqlite` | `createSqliteModule` | Ephemeral query cache | `dbPath` (defaults to `TOME_DB_PATH`) |
| `tome-search-sqlite` | (implementation-defined) | Sync-fed full-text search sink | `dbPath` |
| `tome-http` | `createTomeHttpService` | HTTP service | `port` (default `3847`; fallback `TOME_EDITOR_API_PORT`) |

Implementations may support other kinds, and should reject kinds they don't know with a clear error.

### Normalization rules

- A config **must** have a **query store** (`sync.queryStoreId`): either a query cache, or a store that is itself queryable.
- A flatfile store is required unless a queryable source-of-truth store is configured.
- In the preferred topology (flatfile corpora + a query cache), a server **may** add a full-text search sink automatically.
- `TOME_CORPORA` expands into flatfile corpora only when the config doesn't list explicit `dataStores`.
- `TOME_USER_CONTENT_PATH` adds one user corpus with id `identity`. If that id is already taken, it is an error.
- A session with several corpora **must** use its own dedicated cache path. It must not reuse any one corpus's cache.

## Version 1 (legacy)

`store` (one flatfile entry, optionally with `options.corpora`) plus `cache` (one cache entry) plus `services`. These are normalized into `dataStores` and a default sync wiring when the file is read. Registered in [compatibility.md](./compatibility.md).

## Authorization

```json
{ "authorization": { "implementationId": "allow-everything" } }
```

| `implementationId` | Behavior |
| --- | --- |
| `deny-everything` | The default when `authorization` is omitted |
| `allow-everything` | Explicit grant, for example for local single-operator use |
| `authorization-model` | Policy from the ontology. Requires `types.authorizationModel` in at least one corpus, or startup fails |

Semantics: [access.md](../model/access.md#authorizer).

## Environment variables

| Variable | Meaning | Default |
| --- | --- | --- |
| `TOME_SERVER_CONFIG` | Path to the server config file | Built-in default |
| `TOME_CONTENT_PATH` | A single corpus's **content root** (not `content/data`) | The nearest `content/` directory, searching upward from the working directory |
| `TOME_CORPORA` | A multi-corpus session: comma-separated `id=/abs/path[:readonly]` | — |
| `TOME_DB_PATH` | Query cache path | `{contentRoot}/../data/tome.sqlite` |
| `TOME_USER_CONTENT_PATH` | Content root of one user corpus (id `identity`) | — |
| `TOME_EDITOR_API_PORT` | HTTP port, used when the config doesn't set `options.port` | `3847` |

Legacy `MARLOTH_*` aliases of the `TOME_*` variables are registered in [compatibility.md](./compatibility.md).

## Startup and readiness

1. Normalize the config, then open the stores and install the sync wiring.
2. Start the services. **The HTTP service may start listening before the cache is ready.**
3. Build the cache from the durable stores. While that runs, the server reports that it is **syncing** (see [web-api.md](./web-api.md#readiness)).
4. Mark the server ready, then start watching for changes.
