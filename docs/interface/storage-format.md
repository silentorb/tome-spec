# Storage format (flat-file content root)

## Summary

The normative on-disk contract for a Core Tome **content root**. Any tool can read or write a compatible tree without a Tome server. This doc covers bytes under the content root only. Caches, HTTP and Doc Tome behavior are out of scope.

Concepts: [graph.md](../model/graph.md).

## Content root layout

The content root is a directory, conventionally named `content/`.

```
{contentRoot}/
  data/
    nodes/{shard}/{nodeId}.md              # live nodes
    relationships/{shard}/{digestRest}.json # live relationships
  archive/
    nodes/{shard}/{nodeId}.md              # archived nodes
    relationships/{shard}/{digestRest}.json # archived relationships
  model/
    *.json                                 # model files (flat, no subdirectories)
```

- Live nodes live only under `data/nodes/`, and archived nodes only under `archive/nodes/`. The same split applies to relationships. **Archive status is the file's location**, not a field.
- There is no single combined relationships file.
- Model files sit directly under `model/`. See [model-files/](./model-files/README.md).
- Encoding is UTF-8. JSON files use 2-space indentation and end with a trailing newline.
- Anything derived from the tree (query caches, search indexes) lives **outside** the content root. Deleting derived data must never lose data.

## Node files

### Path

| Rule | Detail |
| --- | --- |
| Id | Uppercase Crockford Base32 ULID `[0-9A-HJKMNP-TV-Z]{26}` |
| Basename | `{nodeId}.md`. The id is the **filename stem** and doesn't need to appear in the file |
| Shard | The first two **entropy** characters, `nodeId[10..12]` (after the 10-character timestamp) |
| Path | `data/nodes/{shard}/{nodeId}.md`, or `archive/nodes/{shard}/{nodeId}.md` |

Example: `01KWN86X6KNBWXKBG5EGFMQJXA` → shard `NB` → `data/nodes/NB/01KWN86X6KNBWXKBG5EGFMQJXA.md`.

### Content

YAML frontmatter between `---` lines, followed by an optional markdown body:

```markdown
---
title: Example
alias: Ex
---
Body text.
```

**Parse:**
- Strip an optional UTF-8 BOM.
- The file **must** start with `---`, a YAML block, and a closing `---`, followed by the optional body. Both CRLF and LF are accepted.
- The frontmatter **must** be a YAML mapping. Every key becomes a node property, except `labels`, which is ignored.
- The body is everything after the closing delimiter. It is **not** a frontmatter key on disk.

**Serialize:**
- Write YAML with no forced line wrapping.
- Never write the body as a frontmatter key.
- Normalize body newlines to LF. A non-empty body ends with exactly one trailing newline.
- A node with an empty body is written as frontmatter only, ending with `---\n`.
- Writers **should** keep the existing order of property keys, so diffs stay minimal.

The body is opaque to Core. Link syntaxes and embedded blocks inside it are Doc-owned conventions.

## Relationship files

One relationship per file.

### Path

1. Decode each of `a`, `b` and `type` from Crockford Base32 to 16 bytes.
2. Concatenate them in **authored order**: `bytes(a) ‖ bytes(b) ‖ bytes(type)`, 48 bytes in total.
3. SHA-256, written as 64 **uppercase** hex characters.
4. `{shard}` is the first 2 hex characters, and `{digestRest}` is the remaining 62.

Path: `data/relationships/{shard}/{digestRest}.json`, or `archive/relationships/…`.

### Content (format version 4)

```json
{
  "a": "01EXAMPLESETNODE0000000001",
  "b": "01EXAMPLEMEMBERNODE00000001",
  "type": "01EXAMPLERELTYPE0000000001",
  "properties": { "order": "a0" }
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `a` | ULID | Node at tuple index 0 |
| `b` | ULID | Node at tuple index 1 |
| `type` | ULID | Relationship type id. Trimmed on read |
| `properties` | object | Optional. Omitted when empty |

- There's no stored id. Identity is `(a, b, type)`, and the runtime record id is `{a}:{b}:{type}`.
- Endpoints are **not** sorted. Write them in the order the type's roles define.
- Enum-valued properties hold the **label** string.
- Serialize as pretty JSON with 2-space indentation and a trailing newline.

## Minimal compatible corpus

| Path | Required? |
| --- | --- |
| `data/nodes/`, `data/relationships/` | Yes (may be empty) |
| `archive/nodes/`, `archive/relationships/` | Optional |
| `model/associations.json` | Yes |
| `model/corpus.json` | Yes |
| `model/schema.json`, `model/table-schemas.json`, `model/ontology.json` | Optional |
| The home and archive nodes named in `corpus.json` | Yes |

A compatible writer must:
1. use uppercase ULIDs and the shard rule;
2. write valid frontmatter + body files;
3. write one JSON file per relationship, at the SHA-256 path;
4. store enum labels, not indices;
5. orient each tuple to match its type's roles;
6. archive by location only.

## Not covered

- Query caches, indexes, sessions
- Projections, which are derived (see [graph.md](../model/graph.md#projections))
- Body link syntax, page blocks, Doc-owned model files
- HTTP

## See also

- [model-files/](./model-files/README.md)
- [graph.md](../model/graph.md), [corpora.md](../model/corpora.md)
- [compatibility.md](./compatibility.md)
