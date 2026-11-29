# `schema.json` (enums and relationship rules)

Version **1**. A shared model file. It declares **enums** and legacy **relationship rules**. It is not a cache schema. Model: [graph.md](../../model/graph.md#enum-properties).

## Shape

```json
{
  "version": 1,
  "relationshipRules": [
    {
      "id": "r1",
      "sourceTypeId": "01EXAMPLETYPETABLE00000001",
      "type": "includes",
      "allowedTargetTypeIds": ["01EXAMPLETYPETABLE00000002"]
    }
  ],
  "enums": {
    "priority": {
      "options": ["Low", "Medium", "High"],
      "default": "Medium",
      "defaultOrder": "asc",
      "values": { "High": 4 }
    }
  }
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `version` | yes | Number |
| `relationshipRules` | no | Array. Default `[]` |
| `enums` | no | Object keyed by enum id. Default `{}` |

## Enum definition

| Field | Required | Core / Doc | Notes |
| --- | --- | --- | --- |
| `options` | yes | Core | A non-empty array of label strings. **Array order is the canonical sort order**, and caches index into it |
| `default` | yes | Core | One of `options`. The value used when a property is unset |
| `values` | no | Core | A map from option label to a number. Keys are a subset of `options`. The meaning is defined by whoever consumes it, and it is not used for sorting |
| `defaultOrder` | no | Doc-owned | `"asc"` / `"desc"`: dropdown display order. Preserve it |

- The enum id is the property key it governs, and type-table columns may reference it by `enumId`.
- Stored properties hold **labels**. See [graph.md](../../model/graph.md#enum-properties).
- Enums are unioned across corpora. The same id with different `options` **must** fail the session open.

## Relationship rule (legacy)

| Field | Notes |
| --- | --- |
| `id` | Non-empty string |
| `sourceTypeId` | Type ULID. The rule applies when it is among the source node's types ([core-ontology.md](../../model/core-ontology.md#type-identity)) |
| `type` | A relationship slug. Legacy key `label` is accepted on read |
| `allowedTargetTypeIds` | Type ULIDs. One of them must be among the target's types |

Endpoint constraints are moving to `associations.json` `endpoints`. Servers **may** use rules to validate links, and **must** preserve them.
