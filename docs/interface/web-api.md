# Core HTTP API

## Summary

The Core HTTP API reads and writes the graph and exposes enough server and model metadata that clients don't have to use the node routes blindly. Core routes are **general resource routes**. Layers such as Doc Tome add their own routes on the same server, and refined documentation payloads belong on those layer routes, never on Core routes.

Model: [graph.md](../model/graph.md), [access.md](../model/access.md), [querying.md](../model/querying.md).

## Conventions

### Transport

- Paths start with `/api/`. Request and response bodies are JSON (`Content-Type: application/json`).
- Node ids in paths are ULIDs, and path matching on them is case-insensitive.
- **Projection types** are written `{relationshipTypeId}:{0|1}`. When they appear in a path segment, they are URL-encoded.
- Clients must use the listed method. Paths and methods not listed here (and not defined by a layer) return `404 { "error": "not found" }`.

### Errors

Errors are `{ "error": string }`, sometimes with extra fields.

| Status | Meaning |
| --- | --- |
| 400 | Invalid input (the message says which) |
| 401 | Missing credentials where they are required |
| 403 | `forbidden` (the authorizer denied the request), `protected node`, or `corpus readonly` |
| 404 | `not found` (unknown node or relationship, or an unknown route) |
| 409 | A state conflict: `duplicate`, `already archived`, `not archived` |
| 500 | Unexpected server error (`error` is the message) |
| 503 | `cache_syncing` or `dormant` (see [Readiness](#readiness)) |

### Readiness

The server may accept connections before it can serve. It isn't ready while its cache is still **syncing**, or while it is **dormant**. In both cases:
- `GET /api/health`, `GET /api/me`, `/api/sessions` and sign-in routes answer normally. One exception: while dormant because the authentication provider failed, sign-in routes return the dormant `503` too.
- **every other route returns `503`**.

While syncing, the body looks like this:

```json
{ "error": "cache_syncing", "syncing": true, "phase": "…", "progress": 0.4, "current": 120, "total": 300, "message": "…" }
```

`phase`, `progress` (0..1), `current`, `total` and `message` are optional. A server with extensions also reports its first extension load this way, once the cache is synced (`phase` `load_extensions`), and then becomes ready or dormant.

#### Dormant mode

A server goes **dormant** when something it needs in order to operate fails to load. Today that means its extensions: a module import, an editor bundle build, or opening a searcher or authentication provider. A dormant server keeps running just enough to report that it isn't operating and why:

```json
{
  "error": "dormant",
  "dormant": {
    "reason": "extensions",
    "message": "…",
    "failures": [
      { "extensionId": "…", "stage": "import", "message": "…" }
    ]
  }
}
```

- `reason` names what failed to load. Today it is always `extensions`.
- `message` is a human-readable summary.
- `failures` has one entry per failure. Each `stage` is `configuration` (the extensions configuration itself can't be read; `extensionId` is then `extensions.json`), `import`, `editor_bundle`, `searcher` or `authentication`.

A server can go dormant while its cache is still syncing. Health then reports both, and gated routes keep returning `cache_syncing` until the sync finishes.

A dormant server never resumes on its own. It operates again only once it reloads successfully after something outside it changed, such as a corrected configuration. An implementation without extensions never goes dormant.

### Identity

- Credentials are `Authorization: Session <sessionId>`, **or** the same-site cookie `tome_session`. The header wins.
- Missing or unknown credentials mean an anonymous principal.
- There is **no CORS**. Browser clients reach the API through their own origin.
- Every Imp query consults the authorizer's query decision, and every write consults the modification decision with the family named below. A denial returns `403 { "error": "forbidden" }` before anything is written.

## Metadata

### `GET /api/health`

Not gated by readiness or authorization.

```json
{ "ok": true, "ready": true, "syncing": false, "principal": null, "phase": "ready", "progress": 1, "message": "cache ready" }
```

`principal` is `{ "accountNodeId": ULID }` or `null`. While syncing, `ready` is `false`, `syncing` is `true`, and the optional progress fields from [Readiness](#readiness) appear. While dormant, `ready` is `false` and the response has a `dormant` object, shaped like the one in the dormant `503` body ([Dormant mode](#dormant-mode)).

### `GET /api/me`

`{ "principal": { "accountNodeId": "…" } | null }`

### `GET /api/corpora`

The session's corpus catalog.

```json
{
  "corpora": [
    {
      "id": "main",
      "access": "readwrite",
      "label": "Example",
      "homeNodeId": "01EXAMPLEHOME0000000000001",
      "archiveNodeId": "01EXAMPLEARCHIVE0000000001",
      "workspace": { "version": 1, "homeNodeId": "…", "archiveNodeId": "…", "protectedNodeIds": ["…"], "archiveNodeTitle": "Archive" }
    }
  ]
}
```

- `label` is `branding.appTitle`, falling back to the corpus id.
- `workspace` is the corpus's [`corpus.json`](./model-files/corpus.md) document as read, **including any superset fields**, plus `archiveNodeTitle` (the archive hub's title).

### `GET /api/schema`

`{ "schema": <parsed schema.json> }`. In a multi-corpus session, this is the merged view. See [model-files/schema.md](./model-files/schema.md).

### `GET /api/type-tables`

`{ "typeTables": [{ "id": ULID, "title": string }] }`: every type table in the session.

### `GET /api/relationships/types`

`{ "types": [{ "type": "{typeId}:{0|1}", "label": string }] }`: one entry per **projection type** that a client can link with. `label` is the role title for that endpoint index.

## Identity sessions

### `POST /api/sessions`

- Body: `{ "accountNodeId": string }`.
- Success: `201 { "session": { "id": string, "accountNodeId": string } }`, and the response sets the `tome_session` cookie.
- `400` for invalid JSON, for a body that isn't an object, or for an empty `accountNodeId`.
- When a user corpus is configured: `400 { "error": "unknown_account" }` if the id isn't an account.

### `DELETE /api/sessions`

- Signs out the session named by the request's credentials, and clears the cookie.
- Success: `200 { "ok": true }`.
- `401` when there are no credentials. `404 session not found`.

## Reads

### `GET /api/nodes/search`

| Query parameter | Notes |
| --- | --- |
| `q` | The search text. An empty value means **browse** (titles in order) |
| `limit` | Default `20` |
| `allowedTypeIds` | Comma-separated type ids. Results are restricted to nodes whose types ([core-ontology.md](../model/core-ontology.md#type-identity)) include one of them |
| `role` | `title` or `content` (default). See [querying.md](../model/querying.md#search) |

Response: `{ "results": NodeSummary[], "searchAvailable": boolean }`. `searchAvailable` reports whether a searcher is bound for `role`.

`NodeSummary`:

| Field | Notes |
| --- | --- |
| `id`, `title` | — |
| `primaryTypeTitle` | The title of the node's primary **direct** type (first by title among its direct types), or `null` |
| `corpus` | Owning corpus id (multi-corpus sessions) |
| `corpusReadonly` | `true` when the owning corpus is readonly |

Layers may add more parameters (for example a picker's active corpus) and more result fields (for example match previews). Core servers may ignore unknown parameters, and clients must ignore unknown fields.

### `POST /api/nodes/query`

Runs an Imp query. See [querying.md](../model/querying.md#query-contract) and [imp-query.md](./imp-query.md).

- Body: `{ "graph": ImpGraph, "context"?: { "pageNodeId"?, "parameters"?, "allowedTypeIds"?, "searchRole"? } }`.
- Response: `{ "columns": string[], "rows": object[] }`.
- `400 graph object required`. `403 forbidden` (query decision).

This is the only Imp query endpoint for the graph. Imp graphs always travel in the POST body, never in the URL. The endpoint has one fixed signature, with no `action` or command multiplexing.

### `GET /api/graph/full`

A snapshot of the whole **live** graph.

```json
{
  "graph": {
    "nodes": [{ "id": "…", "title": "…", "labels": ["…"], "group": "…" }],
    "relationships": [{ "id": "{source}:{type}:{target}", "source": "…", "target": "…", "type": "{typeId}:{0|1}" }]
  }
}
```

- Nodes: every live node.
  - `labels` is `["TypeTable"]` for a type table, else `[primaryTypeTitle]` for an instance, else `["Node"]`.
  - `group` is the type table's own title (or `"TypeTable"` if it is untitled), else the instance's type title, else `"Node"`.
- Relationships: every **projection** between live nodes. Registered types contribute both directions.

## Writes

All writes go through the authorizer's modification decision (family in brackets), and they follow ownership routing ([corpora.md](../model/corpora.md#ownership-and-routing)).

### `POST /api/nodes` [`node.create`]

- Body: `{ "title": string, "body"?: string, "corpus"?: string }`. `body` is markdown, and `corpus` defaults to the primary corpus.
- Response: `{ "node": { "id": ULID, "title": string } }`.
- `400 title required` / `invalid title`. `404 corpus not found`. `403 corpus readonly`.

### `PATCH /api/nodes/:id/properties` [`node.property`]

Sets a **structured** column value (`imp_graph` / `json`) of the node, as an instance of a type table. The value is stored on the node or on the instance's is-a relationship to the type table, depending on the column's `storage`.

- Body: `{ "databaseId": ULID, "property": string, "value": any }`. `databaseId` is the type table, and `property` is the column key.
- Response: `{ "ok": true }`.
- `400` when `databaseId` or `property` is missing, for an `invalid column`, or for an `invalid value`. `404`.

### `DELETE /api/nodes/:id` [`node.delete`]

Deletes the node and every relationship that touches it. Response: `{ "ok": true }`. `404`. `403 protected node`.

### `POST /api/nodes/:id/archive` [`node.archive`] · `POST /api/nodes/:id/unarchive` [`node.unarchive`]

See [graph.md](../model/graph.md#archive). Response: `{ "ok": true }`. `404`. `403 protected node`. `409 already archived` / `not archived`.

### `POST /api/nodes/:id/connections` [`connection.link`]

Creates a relationship **from** this node.

- Body: `{ "type": "{typeId}:{e}", "targetId": ULID }`. The node is placed at index `e` and the target at the other index.
- Response: `{ "ok": true }`.
- `400` when `type`/`targetId` are missing, for `target type not allowed` (an endpoint constraint), or for an `unresolvable relationship type`. `404` (source or target). `409 duplicate`.

### `DELETE /api/nodes/:id/connections/:type/:targetId` [`connection.unlink`]

Deletes the relationship read as projection `:type` from `:id` to `:targetId`. Response: `{ "ok": true }`. `404`.

### `PATCH /api/nodes/:id/connections/:type/:targetId` [`connection.property`]

Sets one property on that relationship. Membership scalars are set this way, from the member's side through the projection `{setType}:1`.

- Body: `{ "property": string, "value": string | null }`. `null` clears the property, and enum values are labels.
- Response: `{ "ok": true }`.
- `400 property required` / `invalid value`. `404`.

## Reserved routes

`GET /api/nodes/:id` and `PATCH /api/nodes/:id` are **reserved for Core**: the general single-node read (id, corpus, title, properties, body) and the general update (title, properties, body). **Their request and response shapes are not yet specified.** See [Open questions](#open-questions).

## Not Core

These are not part of Core Tome: home and workspace chrome, sign-in flows (`/api/auth/*`, which belong to an authentication provider), page assembly, table views and rows, relation tables, saved views, quick links, user settings, extension bundles, diagnostics. Servers may implement them as layer routes.

## Open questions

- **Single-node read and update.** Core has no specified way yet to read one node with its body, or to replace a node's title or body. The paths `GET`/`PATCH /api/nodes/:id` are reserved for this. Until the shapes are specified, implementations may serve layer payloads on these paths, and Core clients must not rely on those payloads.
- **Scalar membership values** can be set through the connection property route. A dedicated Core route for type-table scalars hasn't been specified.

## See also

- [server-config.md](./server-config.md)
- [imp-query.md](./imp-query.md)
- [architecture/sync.md](../architecture/sync.md): what readiness covers
