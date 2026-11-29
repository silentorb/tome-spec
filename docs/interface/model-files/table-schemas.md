# `table-schemas.json` (type-table columns)

Version **1**. A shared model file. It holds the column definitions for type tables, keyed by type-table node ULID. Model: [sets-and-type-tables.md](../../model/sets-and-type-tables.md).

## Shape

```json
{
  "version": 1,
  "tables": {
    "01EXAMPLETYPETABLE00000001": {
      "columns": [
        { "key": "status", "name": "Status", "type": "select", "enumId": "priority" },
        { "key": "filter", "name": "Filter", "type": "imp_graph", "storage": "node" },
        { "key": "related", "name": "Related", "type": "relation", "association": "01EXAMPLERELTYPE0000000002", "endpoint": 0 }
      ]
    }
  }
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `version` | yes | Number |
| `tables` | yes | An object. Each key **must** be a valid node ULID |
| `tables.*.columns` | yes | An array. Column `key` values **must** be unique within a table |

An entry here makes its node a **type table**.

## Column

| Field | Applies to | Notes |
| --- | --- | --- |
| `key` | all | Column identity, and the property key that holds the value |
| `name` | all | Display label |
| `type` | all | See the types below |
| `enumId` | `select`, `status`, `multi_select` | An enum id from `schema.json` |
| `storage` | scalar, structured | `"edge"` (default): the value is on the instance's is-a relationship to the type table (legacy: the set-trait relationship that types it). `"node"`: the value is on the instance node |
| `association` | `relation` | A relationship type ULID. The field name is legacy |
| `endpoint` | `relation` | `0` or `1`: the index the column's host occupies |

**Types:**

| Group | Types |
| --- | --- |
| Scalar | `checkbox`, `date`, `email`, `files`, `multi_select`, `number`, `phone_number`, `rich_text`, `select`, `status`, `text`, `url` |
| Structured | `imp_graph` (a raw Imp graph JSON), `json` (an opaque object) |
| Relation | `relation` |

- A relation column reads the host's outgoing projections `{association}:{endpoint}`.
- Computed columns are **not** declared here. They are Doc-owned.
- How a column is presented is not encoded here. Future display-only column options would be Doc-owned fields under the [superset rule](./README.md#superset-rule).
