# Unified EncyK integration and explicit QID intake (1.0.0-rc.1)

## From discovery to documentary handoff

| Stage | Artifact or operation | Authority boundary |
|---|---|---|
| Search / scope | Indexed candidates, QIDs, proposed scope | Aggregated edges are not statement-level proof |
| Explicit pull | `encyk.skope-pull/1.0` | Immutable finished-job inventory; not a frozen scope |
| Extraction | Lossless admitted source records | Original locators and provenance must be retained |
| Handoff | `encyk.source-evidence-handoff/2.0.0` | Explicit transmission; Médiathèque owns persistent accepted bytes |
| Downstream | References and separately admitted semantic mapping | No Skope canonical admission or publication |

The combined code tree retains native Portfolio functions and the separate advanced Manager. A code upgrade does not move dumps, indexes or campaigns. In the C2 source-first path, an index hit is discovery evidence only; actual source extraction and receipt correlation are distinct. The reported fixture validation is not validation against the real Windows data volume. See [C2 Source Access and Evidence](C2-Source-Access-and-Evidence).

### Snapshot code landmarks (static review)

- `skope/encyk_fusion.py` — `status`, `pull_completed_job`
- `skope/source_access.py` — `stamp`, `ro`, `WikidataGraph`, `WikidataReader`
- `skope/extraction.py` — `profiles`, `load_profile`, `runtime_reader_diagnosis`, `preflight`
- `skope/portfolio.py` — `status`, `inventory`, `discover`, `suggest_drafts`
- `encyk/00_system/integrations/skope_bridge.py` — `BridgeError`, `NoRedirect`, `SkopeClient`, `inspect_result`
- `tests/test_full_extraction.py` — `FullExtractionTests`
- `tests/test_mediatheque_receipt_correlation.py` — `test_receipt_matches_without_claiming_authority`, `test_receipt_rejects_unverifiable_claims`, `test_receipt_rejects_wrong_version_locator`

Owner documentation: `README_FUSION_1_0_FR.md`, `encyk/00_system/docs/architecture.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

Skope `1.0.0-rc.1` contains the EncyK `0.14.0` code tree under **`encyk/`**. The repository contains both engines, but **the data volumes are separate** and the EncyK Manager remains its own GUI. This is a code integration, **not** an unattended migration of the EncyK dataset or a merger of the evidence authorities.

## Check the local integration

1. Start `Start_Skope.cmd`; it expects Python **3.12** at `%LOCALAPPDATA%\Programs\Python\Python312\python.exe` and the finalized `D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite` index.
2. Open `http://127.0.0.1:21140`; use the **EncyK Intake** panel to check component status.
3. Or inspect `GET /api/encyk/status`. It reports local code/contract existence and basic `D:` path presence. It **does not** independently verify the entire data volume or grant access to canonical publication.

Typical status fields: `candidate`, `engine_present`, `bridge_present`, `source_handoff_contract_present`, `data_root_present`, `wikidata_index_present`, `data_root_migrated: false`, `canonical_writes_enabled: false`.

## Import a finished Skope QID job

1. Run the ordinary **QID collection** workflow and wait until its `32`-character lowercase hexadecimal job ID is **completed** (`GET /api/large/status?job=...`).
2. In **EncyK Intake**, enter the completed job ID, read the limitations and check the explicit confirmation box.
3. The browser sends `POST /api/encyk/pull` with JSON `{"job":"<32-hex-id>","confirmed":true}` from the **same-origin local UI**. This particular action also requires an `Origin` header and `Content-Type: application/json`; plain scripts without `Origin` are refused by this route.
4. The bundled EncyK `skope_bridge.py` checks the source job, ZIP entry whitelist, QID count/order, checksums and existing receipt before writing under `D:\EncyKlopedia\20_evidence\external-intake\skope\<job-id>\` (or the corresponding `ENCYK_DATA_ROOT`). The exact ZIP and a versioned receipt are retained. An identical import can be idempotent; conflicting bytes are rejected.

**This is an external QID selection inventory**, not an original complete Wikidata source record. Import does not execute a new Skope collection, accept a scope freeze, create a canonical Kristal, write EncyK's compact SQLite index, or automatically trigger Médiathèque handoff.

## Optional advanced EncyK Manager (Windows)

`Start_EncyK_Manager.cmd` is a **separate launcher**, and it **refuses** to start until the expected junctions in `encyk/` are configured. Verify the existing `D:` directories and **preview** the provided PowerShell script before making any changes:

```powershell
pwsh -File .\encyk\configure_data_on_D.ps1
# After reviewing exact paths and backups, if appropriate:
pwsh -File .\encyk\configure_data_on_D.ps1 -Apply
.\Start_EncyK_Manager.cmd
```

The actual CLI/GUI and data availability must be checked on the operator's Windows machine. Never point the script at an unreviewed, empty replacement data root. The configuration step is **user-authorized**, not part of the Skope server startup.

## Separate downstream approval

- **`encyk.skope-pull/1.0`**: Skope QID inventory → guarded EncyK external intake.
- **`encyk.source-evidence-handoff/2.0.0`**: separately verified EncyK evidence → reviewed handoff to Médiathèque kOA.
- **diK / Authoring Kit**: independent decisions and canonical Kristal publication, **not executed by Skope**.

Source files: `skope/encyk_fusion.py`, `skope/api.py`, `skope/static/encyk-intake.js`, `encyk/00_system/integrations/skope_bridge.py`, `encyk/00_system/contracts/skope-pull/1.0.0/README.md`, `SKOPE_UNIFIED_BUILD.json`, `tests/test_encyk_unified.py`.
