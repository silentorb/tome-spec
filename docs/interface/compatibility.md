# Compatibility

## Summary

Core Tome is still at the prototype stage, but external consumers depend on its **storage format** and its **configuration**. Changes to those surfaces default to **dual-support**: the new form is added, and the legacy form keeps working for a few versions. Every kept legacy form is listed in the registry below.

## Requirements

### Compatibility-sensitive surfaces

Dual-support applies to:
- Core model files ([model-files/](./model-files/README.md))
- the flat-file storage layout and file formats ([storage-format.md](./storage-format.md))
- the server config file and environment variables ([server-config.md](./server-config.md))

The HTTP API isn't dual-supported at this stage. HTTP changes break cleanly, and every implementation and client changes in lock-step.

### Decision rule

1. If the change doesn't touch a compatibility-sensitive surface, break it and migrate dependents.
2. If dual-support is cheap and clear, add the new form, keep the legacy form, register it below, and move known corpora to the new form.
3. If dual-support is costly or unclear, it's a design decision: choose dual-support, a hard break, or a redesign, explicitly.

### Dual-support rules

- Readers **must** accept both forms. When both are present, the new form wins.
- Writers **must** write the new form only.
- Every legacy form kept **must** have a row in the registry. It may be removed only by deleting the row in the same change.

## Legacy registry (Core surfaces)

Layers keep their own registries for the surfaces they own.

| Id | Surface | Legacy form | Replacement | Notes |
| -- | ------- | ----------- | ----------- | ----- |
| `associations-perspectives-key` | model file | `associations.json` entry key `perspectives` | `roles` | `roles` wins when both are present. See [associations.md](./model-files/associations.md#legacy-perspectives) |
| `associations-missing-role-ids` | model file | Entry without `roleIds` | Explicit `roleIds` | Readers bridge deterministic ids. See [associations.md](./model-files/associations.md#role-id-bridging) |
| `redeclared-core-relationship-type` | model file | `associations.json` entry (or relationship-type node) whose id is a [core ontology](../model/core-ontology.md) id | No entry: the core is built in | Ignored on read; the core definition wins. See [associations.md](./model-files/associations.md#core-ids) |
| `set-membership-typing` | stored relationships | Membership in a type table through a set-trait type other than is-a, counted as typing | is-a relationships | Counts as a direct type only when the type table has a type-table schema entry, or is an ontology role type table. is-a wins for scalars when both exist. See [core-ontology.md](../model/core-ontology.md#type-identity) |
| `corpus-json-filename` | model file | `model/workspace.json` | `model/corpus.json` | Read only when `corpus.json` is absent. Never merged with it |
| `schema-rule-label-key` | model file | `schema.json` relationship rule key `label` | `type` | — |
| `server-config-v1` | server config | `store` + `cache` (+ `store.options.corpora`) | v2 `dataStores` + `sync` | Normalized on read |
| `marloth-env-aliases` | environment | `MARLOTH_CONTENT_PATH`, `MARLOTH_DB_PATH` | `TOME_CONTENT_PATH`, `TOME_DB_PATH` | Historical prefix. `TOME_*` wins |
| `legacy-cache-filename` | environment default | `{contentRoot}/../data/marloth.sqlite` | `{contentRoot}/../data/tome.sqlite` | The legacy file is used only when the new one is absent |

## See also

- [model-files/README.md](./model-files/README.md#superset-rule): the superset rule allows additive amendments without dual-support
