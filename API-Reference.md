# Local HTTP API — Skope 1.0.0-rc.1

The server binds only to loopback (`127.0.0.1` by default; CLI and supplied Windows launcher default to port `21140`) and uses `ThreadingHTTPServer`. **Not a public service**: no remote authentication boundary is provided. Browser POSTs require a matching Origin; POST JSON bodies have a 65,536-byte cap. The EncyK intake POST additionally requires **an explicit Origin and JSON Content-Type**, even for an API client.

## Newly integrated EncyK routes (RC1)

| Method | Endpoint | Purpose and limitations |
| --- | --- | --- |
| GET | `/api/encyk/status` | Reports presence of bundled EncyK source/bridge/contracts and basic data paths; no deep `D:` integrity check |
| POST JSON | `/api/encyk/pull` | `{"job":"<32 lowercase hex>","confirmed":true}`; same-origin browser action importing an already completed QID job into noncanonical external intake |

`POST /api/encyk/pull` verifies origin, JSON type, confirmation, job ID and bridge import checks. It **does not** acquire new Wikidata records, approve identity crosswalks, write canonical Kristal files or send a Médiathèque handoff. See [Unified EncyK Intake](Unified-EncyK-Intake).

## Existing GET routes

| Endpoint | Main query parameter / use |
| --- | --- |
| `/api/meta` | Compact index metadata and source identity |
| `/api/config` | Configuration and `server_release` (`1.0.0-rc.1`) |
| `/api/diagnostics/reader` | Running Python and source reader/locator diagnosis |
| `/api/kristals` | Workspace catalog and active Kristal |
| `/api/scope-profiles`, `/api/scope-profiles/catalog` | Profiles / validated catalog and errors |
| `/api/search?q=...`, `/api/node?qid=...`, `/api/branches?root=...` | Indexed search and graph discovery |
| `/api/large/latest`, `/api/large/status?job=...`, `/api/large/result.zip?job=...` | QID collection state and completed ZIP |
| `/api/extract/profiles`, `/api/extract/latest`, `/api/extract/status?job=...` | Full-record extraction configuration/state |
| `/api/author-campaign/preview?profile=...`, `/api/author-campaign/latest`, `/api/author-campaign/status?job=...` | Catho campaign |
| `/api/reconciliation/people`, `/api/reconciliation/detail`, `/api/reconciliation/export.zip` | Individual identity review |
| `/api/reconciliation/batch/status`, `/api/reconciliation/batch/results`, `/api/reconciliation/batch/export.zip` | Batch identity analysis/review artifacts |

## Existing POST JSON routes

| Endpoint | Input / effect |
| --- | --- |
| `/api/preview` | Validated top-level scope recipe → bounded preview |
| `/api/export` | Validated top-level recipe → noncanonical proposal ZIP |
| `/api/kristals/select`, `/api/kristals/add` | Select/add local workspace |
| `/api/scopes/open-folder` | Open local scope folder (Windows) |
| `/api/large/start`, `/api/large/pause`, `/api/large/open`, `/api/large/copy` | Explicit QID job operations |
| `/api/extract/preflight`, `/api/extract/start`, `/api/extract/pause`, `/api/extract/open` | Full-source preflight and explicit extraction |
| `/api/author-campaign/start`, `/api/author-campaign/pause`, `/api/author-campaign/resume` | Catho campaign |
| `/api/reconciliation/decision` | Guarded documented individual reviewer decision |
| `/api/reconciliation/batch/start`, `/api/reconciliation/batch/stage` | Offline ranking and unverified proposal staging |
| `/api/reconciliation/batch/validate-reviewed`, `/api/reconciliation/batch/confirm-reviewed` | Dry-run CSV validation and guarded confirmation |

The `/api/*` routes above are backed by `skope/api.py`. No `/api/portfolio/*` route exists; v11 portfolio processing is **CLI only**.

## Examples

These examples assume the direct `serve` CLI default (21140). For a launcher session, use the URL printed by that launcher.

```bash
curl http://127.0.0.1:21140/api/config
curl http://127.0.0.1:21140/api/encyk/status
curl -X POST http://127.0.0.1:21140/api/preview \
  -H 'Content-Type: application/json' --data-binary @fixtures/demo.recipe.json
```

`/api/preview` only works if the sample root exists in the connected finalized index. Avoid issuing `POST /api/encyk/pull` from generic scripts: use the local UI so the same-origin confirmation requirements are satisfied. HTTP start replies do **not** guarantee job completion.
