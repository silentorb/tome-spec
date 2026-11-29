# Corpora

## Summary

A **corpus** is one content root: its own nodes, relationships and model files. A server session opens **one or more corpora** and presents them as one graph:
- reads are a union;
- writes go to the owning corpus;
- relationships that cross corpora are written to both.

Corpora are either **design corpora** (domain content) or **user corpora** (identity content).

## When to read this

- Opening several content roots in one session
- Deciding where a write goes
- Merging model files across corpora
- Readonly corpora

## Requirements

### Corpus identity

- Each corpus in a session has a stable **id** (a slug), a content root, and an **access mode**.
- The session catalog of corpora exposes, for each corpus:
  - its id;
  - its access mode;
  - a display label (from `branding.appTitle`, else the id);
  - its home node and archive hub;
  - its corpus metadata document.
- On the wire, use `corpus` for a corpus id. Use an `Id` suffix only where a corpus object and a corpus id appear side by side.

### Access mode

- `readwrite` (default) or `readonly`.
- A server **must never** write nodes, relationships or model files to a readonly corpus. Mutations that would do so **must** fail with `corpus_readonly`.
- One session may mix access modes.

### Ownership and routing

- Every node belongs to exactly one corpus, its **owner**. Callers address nodes **by id only**, and they must not need to know where a node is stored.
- The session keeps a routing map `node id → owning corpus`, updated on create, delete and sync.

| Object | Written to |
| --- | --- |
| Node (body, properties) | Its owning corpus |
| Relationship between nodes of one corpus | That corpus |
| **Cross-corpus relationship** | **Both** endpoint corpora, as identical copies of `(a, b, type, properties)` |
| New node with an explicit `corpus` | That corpus |
| New node without a corpus | The session's primary (first-listed) corpus |
| Model file entry | The corpus that owns the entry or its type node |

- A cross-corpus write, update or delete **must** apply to both copies. If either corpus is readonly, it **must** be refused.
- On read, the session **dedupes** relationships by `(a, b, type)`.
- If two copies of a cross-corpus relationship disagree on properties, the session **must fail to open**.
- If one copy is missing and both corpora are writable, the server **should heal** by writing the missing copy. If the missing side is readonly, the server leaves it alone and the relationship still appears from the copy that exists.
- In a single-corpus session, a relationship whose other endpoint is absent is kept on disk and skipped by derived views.

### Session open failures

Opening a session **must fail** on any of these:
- the same node id in two corpora;
- the same relationship type id with conflicting definitions;
- the same enum id with conflicting `options`;
- cross-corpus relationship copies that disagree.

### Model merge

Model files are of two kinds:

| Kind | Files | In a session |
| --- | --- | --- |
| **Shared model** | `associations.json`, `schema.json`, `table-schemas.json`, `ontology.json` (and Doc-owned shared files) | **Unioned** in memory. A merged file is never written back |
| **Local metadata** | `corpus.json` (and Doc-owned local files) | Kept **per corpus**. Never flattened |

- The [core ontology](./core-ontology.md) is present in every session before any corpus model file is read, and core ids are never taken from a corpus.
- Relationship types, table schemas and ontology contributions are unioned by id. Corpora that share a relationship type **must** use the same ULID with an identical definition. Matching titles alone don't merge.
- `schema.json` relationship rules and enums are unioned, subject to the conflict rules above.
- Each corpus keeps its own home node and archive hub. Archive state is computed against every corpus's hub.

### Design and user corpora

- **Design corpora** hold domain content.
- **User corpora** hold identity content: account and permission nodes, and identity-provider bindings. See [access.md](./access.md).
- Account and role nodes **must not** be stored in design corpora.
- Both kinds use the same storage format and graph machinery. A session may open them together. One user corpus may be shared by many design sessions.

## Design rationale

- **Union reads with owner-routed writes** keep every corpus a self-contained git repository, while still allowing links across them.
- **Dual-writing cross-corpus relationships** means each repository describes every link it takes part in, so neither repo depends on the other's history.
- **Strict failure on conflicts.** Silently picking a winner would corrupt one of two independent sources of truth.

## Configuration

How a session lists its corpora is in [server-config.md](../interface/server-config.md).

## See also

- [graph.md](./graph.md)
- [access.md](./access.md)
- [model-files/corpus.md](../interface/model-files/corpus.md)
