# Search

## Summary

A **searcher** answers text queries for one or both **roles** (`title`, `content`). Some searchers keep their own index, which is fed by the sync fabric. Others query the source-of-truth store directly. Model: [querying.md](../model/querying.md#search).

## Guidance

- **Roles.** Bind one searcher per role. The same searcher may serve both. If exactly one searcher is configured, it serves both roles.
- **Title searchers** filter on titles and aliases, then rank by relevance: exact match, then prefix, then word-boundary, then substring, then shorter, then alphabetical. Ranking in application code is acceptable here.
- **Content searchers** rank indexed title, alias and body text. A full-text engine with BM25-style scoring is typical. Don't post-filter or re-sort content results in application code. Adding presentation-only fields is fine.
- **Sync-fed indexes** are ephemeral sinks in `dataStores`, wired with observe edges ([sync.md](./sync.md)). A host may add one automatically for the flat-file + cache topology.
- **Same-database indexes** (for example a generated full-text column) need no sync edge.
- **Failure.** If a searcher can't open, its role is unavailable (`searchAvailable: false`). The rest of the server keeps running.
- **Browse is not search.** An empty query lists titles in order, without involving the searcher.

## See also

- [web-api.md](../interface/web-api.md#get-apinodessearch)
- [imp-query.md](../interface/imp-query.md#search)
