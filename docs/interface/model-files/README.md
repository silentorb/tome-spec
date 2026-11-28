# Model files

## Summary

Model files are the JSON files directly under `{contentRoot}/model/`. Core Tome specifies five of them. Others belong to layers built on Core, such as Doc Tome. Every Core server must preserve all of them.

## Superset rule

Core model files are **open for amendment**. Any layer built on Core Tome may define a **superset** of a Core file.

- **The spec defines Core fields only**, along with their meaning and validation.
- **Extra fields are allowed.** A layer may add fields to a Core file and may impose stricter requirements on its own superset. For example, a layer may require a field that Core treats as optional or doesn't know about.
- **Core servers must accept and preserve unknown fields.** Reading a file and writing it back **must** keep every field Core doesn't recognize, with its value unchanged. Core validation **must not** reject a file because it has unknown fields.
- **Amendments must not change Core meaning.** A layer may not redefine, retype or repurpose a Core field.
- **Whole files Core doesn't own are preserved as is.** A Core server never rewrites them, and treats them as opaque.

## Core files

| File | Version | Kind | Doc |
| --- | --- | --- | --- |
| `associations.json` | 1 | Shared model | [associations.md](./associations.md): relationship type registry |
| `schema.json` | 1 | Shared model | [schema.md](./schema.md): enums and legacy relationship rules |
| `table-schemas.json` | 1 | Shared model | [table-schemas.md](./table-schemas.md): type-table columns |
| `ontology.json` | 1 | Shared model | [ontology.md](./ontology.md): ontology role type tables |
| `corpus.json` | 1 | Local metadata | [corpus.md](./corpus.md): corpus identity and anchors |

**Shared model** files are unioned across a multi-corpus session. **Local metadata** stays per corpus. See [corpora.md](../../model/corpora.md#model-merge).

## Doc-owned files

Core servers **must** preserve these files and **must not** interpret them. They are listed here only so that servers know to leave them alone.

| File | Kind |
| --- | --- |
| `views.json` | Shared |
| `dynamic-properties.json` | Shared |
| `extensions.json` | Shared |
| `sequencing.json` | Shared |
| `redirects.json` | Local |

Any other file under `model/` is opaque to Core and must be preserved too.

## Common rules

- Each file has a numeric `version` field.
- Serialize with 2-space indentation and a trailing newline.
- Ids are ULIDs, compared exactly.
- A missing optional file means the same as an empty one.

## See also

- [storage-format.md](../storage-format.md)
- [compatibility.md](../compatibility.md)
