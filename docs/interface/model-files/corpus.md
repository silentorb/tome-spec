# `corpus.json` (corpus metadata)

Version **1**. Local metadata: kept per corpus and never merged across corpora. It gives the corpus's identity anchors. Legacy filename `workspace.json`: readers use it only when `corpus.json` is absent, and writers always write `corpus.json`. The two are never merged. Model: [corpora.md](../../model/corpora.md).

## Core fields

```json
{
  "version": 1,
  "homeNodeId": "01EXAMPLEHOME0000000000001",
  "archiveNodeId": "01EXAMPLEARCHIVE0000000001",
  "protectedNodeIds": ["01EXAMPLEHOME0000000000001", "01EXAMPLEARCHIVE0000000001"],
  "branding": { "appTitle": "Example" }
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `version` | yes | Must be `1` |
| `homeNodeId` | yes | ULID. The corpus's entry point node |
| `archiveNodeId` | yes | ULID. The archive hub set. See [graph.md](../../model/graph.md#archive) |
| `protectedNodeIds` | yes | An array of ULIDs that must never be archived or deleted. Should include the home and archive nodes |
| `branding.appTitle` | no | The corpus display label. Defaults to the corpus id |

## Doc Tome superset

Doc Tome extends this file with fields such as `quickLinks`, `graphExplorer`, `staticSite`, the rest of `branding`, `legacy`, `editor`, `spatialGraph` and `schemaDiagram`. It may make some of them **required** in its own superset. Under the [superset rule](./README.md#superset-rule), a Core server:
- **must** accept and preserve these fields;
- **must not** require them;
- **must not** interpret them.

The session corpus catalog returns the whole document, including any superset fields, so that layers can read their own. See [web-api.md](../web-api.md#get-apicorpora).
