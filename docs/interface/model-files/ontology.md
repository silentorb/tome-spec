# `ontology.json` (ontology role type tables)

Version **1**. A shared model file, optional. It names the **type tables** whose instances (is-a kinds) play ontology roles. Model: [ontology.md](../../model/ontology.md#node-authored-ontology), [access.md](../../model/access.md).

## Shape

```json
{
  "version": 1,
  "types": {
    "ontology": "01EXAMPLETYPETABLE00000010",
    "predicate": "01EXAMPLETYPETABLE00000011",
    "memberScope": "01EXAMPLETYPETABLE00000012",
    "relationshipType": "01EXAMPLETYPETABLE00000013",
    "authorizationModel": "01EXAMPLETYPETABLE00000014",
    "authorizationPolicy": "01EXAMPLETYPETABLE00000015",
    "idpBinding": "01EXAMPLETYPETABLE00000016"
  }
}
```

`types` is a **closed** map: only the keys below have meaning, and each one may be omitted on its own. Values are type-table node ULIDs.

| Key | Members are… | Member payload property |
| --- | --- | --- |
| `ontology` | Ontology instances, which activate other entries | — |
| `predicate` | Predicates (selection filters) | `predicate`: a raw Imp graph JSON |
| `memberScope` | Member scopes | `memberScope`: `{ "typeTableId": ULID, "predicateId": ULID }` |
| `relationshipType` | Node-authored relationship types (node id = type id) | `relationshipType`: an object shaped like an [`associations.json` entry](./associations.md#relationship-type-entry) |
| `authorizationModel` | Authorization model instances | — |
| `authorizationPolicy` | Authorization policy nodes | — |
| `idpBinding` | Identity-provider bindings (usually in a user corpus) | — |

- Payload properties are node properties. Declare them on the role's type table in `table-schemas.json`, with `storage: "node"` and type `imp_graph` (for `predicate`) or `json` (for the others).
- Activation rules: [ontology.md](../../model/ontology.md#node-authored-ontology).
- In a multi-corpus session, each corpus's `ontology.json` and graph contribute, and the contributions are unioned.
