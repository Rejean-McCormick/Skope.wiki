# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Scope, pull and evidence handoff remain separate; no direct claim verification or owner adoption.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Data-Formats) · [Home](Home)

## `contracts/scope.recipe.schema.json`

SHA-256: `21a423b467d221eb5d3b20de17827629b0281d507646f64a145a71615356a4fb`

- `$id`: `"https://example.invalid/kristal/skope/0.1/scope.recipe.schema.json"`
- `title`: `"Skope scope recipe (PROPOSAL)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `root` | yes | type="string"; pattern="^Q[0-9]+$" |
| `default_depth` | yes | type="integer"; minimum=0; maximum=8 |
| `branches` | yes | type="object"; additionalProperties=false |
| `direction` | yes | enum=["in","out","both"] |
| `allowed_properties` | yes | type="array"; uniqueItems=true; items: type="string" |
| `max_entities` | yes | type="integer"; minimum=0 |
| `convergence` | yes | type="object"; additionalProperties=false |
| `geography` | no | type="object"; additionalProperties=false |

## `encyk/00_system/contracts/skope-pull/1.0.0/receipt.schema.json`

SHA-256: `b4693ad57dcaa784f6422a4e3bb6a74878b848b39ea54e73dd8a62ac2ac0c9d4`

- `$id`: `"https://local.encyk/contracts/skope-pull/1.0.0/receipt.schema.json"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `true`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `contract` | yes | const="encyk.skope-pull/1.0" |
| `producer` | yes | type="object" |
| `consumer` | yes | type="object" |
| `source_job` | yes | type="string"; pattern="^[0-9a-f]{32}$" |
| `state` | yes | const="imported" |
| `pulled_at` | yes | type="string" |
| `result_zip` | yes | type="object" |
| `inventory` | yes | type="object" |
| `source_kind` | no | enum=["qid_inventory","author_campaign"] |
| `zip_entries` | yes | type="array"; items: type="string" |
| `materialized_files` | no | type="object" |
| `limitations` | yes | type="array"; items: type="string" |

## `encyk/00_system/contracts/source-evidence-handoff/2.0.0/schema.json`

SHA-256: `90086656ea04e2bc012dda5bd95d8ff7b075bb08d1a7bd580fd339d50a0a2428`

- `$id`: `"https://encyk.local/contracts/source-evidence-handoff/2.0.0/schema.json"`
- `title`: `"EncyK Source Evidence Handoff 2.0.0"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="encyk-source-evidence-handoff/v2" |
| `contract` | yes | const="encyk.source-evidence-handoff/2.0.0" |
| `producer` | yes | type="object"; additionalProperties=false |
| `consumer` | yes | type="object"; additionalProperties=false |
| `scope_key` | yes | type="string"; minLength=1 |
| `snapshot_id` | yes | type="string"; minLength=1 |
| `source_system` | yes | type="string"; minLength=1 |
| `created_at` | yes | type="string"; format="date-time" |
| `source_snapshot` | yes | type="object" |
| `scope_config` | no | $ref="#/$defs/fileEntry" |
| `files` | yes | type="array"; minItems=4; items: $ref="#/$defs/fileEntry" |
| `invariants` | yes | type="array"; minItems=1; items: type="string" |
| `handoff_id` | yes | type="string"; pattern="^handoff-[0-9a-f]{20}$" |
| `source_descriptor` | yes | type="object"; additionalProperties=false |

Named definitions: `fileEntry`.
