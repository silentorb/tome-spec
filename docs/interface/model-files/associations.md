# `associations.json` (relationship type registry)

Version **1**. A shared model file. It is the registry of **relationship types**, keyed by type ULID. The filename and the top-level key `associations` are legacy names: the concept is *relationship type*. Model: [ontology.md](../../model/ontology.md).

## Shape

```json
{
  "version": 1,
  "associations": {
    "01EXAMPLERELTYPE0000000001": {
      "roles": ["Members", "Membership"],
      "roleIds": ["01EXAMPLEROLE0000000000001", "01EXAMPLEROLE0000000000002"],
      "traits": ["set"]
    },
    "01EXAMPLERELTYPE0000000002": {
      "roles": ["Cast", "Appears in"],
      "roleIds": ["01EXAMPLEROLE0000000000003", "01EXAMPLEROLE0000000000004"],
      "traits": ["set", "ordered"],
      "endpoints": { "0": { "typeId": "01EXAMPLETYPETABLE00000001" }, "1": {} }
    }
  }
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `version` | yes | Number |
| `associations` | yes | Object keyed by relationship type ULID |

## Relationship type entry

| Field | Required | Core / Doc | Notes |
| --- | --- | --- | --- |
| `roles` | yes | Core | **Exactly two** role labels, for index 0 (`a`) and index 1 (`b`). Each label is a non-empty string (the title), or an object `{ "title": "…", … }`. Legacy key: `perspectives` (see below) |
| `roleIds` | should | Core | Two **distinct** ULIDs, unique across the whole registry. If omitted, they are bridged (see below) |
| `traits` | no | Core | Array. Each entry is a trait key string, or an object `{ "key": "…", …config }`. Keys are unique per type. Known keys: `set`, `ordered`, `symmetric` |
| `endpoints` | no | Core | `{ "0": { "typeId"?: ULID }, "1": { "typeId"?: ULID } }`: the type table allowed at each index. Both keys are required when the field is present, and either may be `{}` |
| `linkExisting` | no | Doc-owned | Boolean UI hint. Preserve it |
| Role label object `linkAdd`, `linkExisting` | no | Doc-owned | UI hints on a role label. Preserve them |

Validation (Core):
- The file root, `associations`, and each entry **must** be objects.
- `roles` **must** have exactly two labels, and each title **must** be non-empty.
- `roleIds`, when present, **must** be two distinct valid ULIDs. Role ids **must** be unique across the merged registry.
- `traits` **must** be an array. Object entries **must** have a non-empty `key`.
- `endpoints[*].typeId`, when present, **must** be a valid ULID.

Trait keys are normalized for comparison (trim, lowercase, `-` → `_`). Preserve unknown trait keys.

## Legacy `perspectives`

`perspectives` is the legacy name of `roles`. Readers **must** accept either, and `roles` wins if both are present. Writers **must** write `roles` only. Registered in [compatibility.md](../compatibility.md).

## Role id bridging

When an entry has no `roleIds`, readers **must** derive them deterministically, so that every implementation agrees. For endpoint `e` in `{0, 1}`:

1. `input = trim(typeId) + ":" + e + ":role"`
2. Run two 32-bit FNV-1a hashes over the **UTF-16 code units** of `input`, with multiplier `16777619` and arithmetic mod 2³²:
   - `h0` starts at `2166136261`;
   - `h1` starts at `2166136261 XOR 0x9E3779B9`.
3. Output 26 characters. For `i` in `0..25`:
   - take `w = (i < 13 ? h0 : h1)`;
   - take the character at index `(w >> ((i mod 13) × 2)) & 31` of the alphabet `0123456789ABCDEFGHJKMNPQRSTVWXYZ`.

Writers **should** persist explicit `roleIds`. Registered in [compatibility.md](../compatibility.md).

## Serialization

- Type keys are sorted.
- Within `traits`, string entries come before object entries, and each group is sorted by key.
- Each label is written as a plain string when it has only a title, and as an object otherwise.
- `roleIds` is always written.
- Unknown fields are preserved. See the [superset rule](./README.md#superset-rule).

## Core ids

The relationship types of the [core ontology](../../model/core-ontology.md) are built into every server. They need no entry here.

- A file **should not** contain an entry whose key is a core id.
- Readers **must** ignore such an entry, and the core definition applies. Registered in [compatibility.md](../compatibility.md).
- Writers **must not** write one.
- The core role ids count toward role-id uniqueness: a corpus type **must not** reuse them.

## Merge

Merging is a union by type id across corpora and across node-authored types, where the node wins, on top of the core ontology, where the core wins. Role-id uniqueness is re-checked on the merged registry. See [ontology.md](../../model/ontology.md#merge-order).
