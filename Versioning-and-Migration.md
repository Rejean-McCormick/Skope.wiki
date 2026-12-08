# Versions, compatibility and safe migration

**Current repository candidate:** `1.0.0-rc.1` (file `VERSION`, `skope/api.py::SERVER_RELEASE`) / package metadata `1.0.0rc1` (PEP 440, `pyproject.toml`). This is a **code-only integration** of Skope `0.15.0-alpha.1` and EncyK `0.14.0` under `encyk/`, not a certified Windows production upgrade.

| Milestone | Significance | Current interpretation |
| --- | --- | --- |
| 0.13.x | Skope as an integrated EncyK feature | Historical compatibility reference |
| 0.14.0–0.14.4 | Standalone Skope, scope explorer, review and batch triage | Existing Skope features remain in the 1.0 candidate |
| 0.15.0-alpha.1 | Native v11 Kristal portfolio CLI | Its implementation is retained in `skope/portfolio.py` |
| EncyK 0.14.0 | Existing source acquisition, Manager and evidence contracts | Code now bundled as `encyk/`, data still outside the repository |
| **1.0.0-rc.1** | Unified code + browser EncyK Intake panel / `encyk.skope-pull/1.0` | Explicit noncanonical QID import; no automatic D: migration or canon write |

## Unified source release baseline

> Source: `docs/UNIFIED_1_0_OPERATIONS.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Current version and layout

- `VERSION = 1.0.0-rc.1`, `pyproject.toml` has PEP 440 `1.0.0rc1`, and `skope/api.py` reports `SERVER_RELEASE = "1.0.0-rc.1"`.
- Skope research features originate from `0.15.0-alpha.1` and run under `skope/` (browser, API, CLI, portfolio).
- EncyK `0.14.0` source and its contracts now reside under `encyk/`; this does **not** automatically create/migrate a data root.
- Existing source dump, compact index, verified manifests, fast locator, jobs and evidence are external under `D:\EncyKlopedia` or a deliberately configured equivalent.

## Safe Windows candidate installation

1. **Back up the existing Skope and EncyK code folders**, and retain independent backups of all source data and evidence on `D:`. Close the old Skope server and EncyK Manager.
2. Place `skope/`, `encyk/`, `config/`, `scopes/`, `Start_Skope.cmd`, `Start_EncyK_Manager.cmd` and the rest of the unified repository together at the target code root. **Never extract the code bundle over `D:\EncyKlopedia`.**
3. Confirm that the configured Python 3.12 interpreter exists, and that `D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite` is already finalized.
4. Run `Start_Skope.cmd`, inspect `GET /api/config` for `server_release: 1.0.0-rc.1` and `GET /api/encyk/status` for code/contract presence. Refresh browser assets after upgrading.
5. The optional native EncyK Manager is launched **separately** with `Start_EncyK_Manager.cmd`, *only after* reviewing and explicitly applying any required existing-data junction configuration; see [Unified EncyK Intake](Unified-EncyK-Intake).
6. Verify local profiles, index and dump-reader preflight before collection. Run fixture tests first. **Do not** assume that the candidate is safe as a wholesale Windows/D: replacement without production qualification.

## Data and authority contracts

- This candidate does not include or move the original data on `D:`; no dump scan, new global index build or canon publication occurs merely from starting Skope.
- Historical Skope/EncyK working paths and identity snapshots must be preserved and audited if migrating operational workflows. `skope/fastio.py` still consumes a prebuilt locator and verified full source.
- A Skope QID inventory is selection intent, not a complete original evidence record. `encyk.skope-pull/1.0` imports it to an **external intake**, without creating a frozen EncyK scope or triggering the separate `encyk.source-evidence-handoff/2.0.0` approval.
- An EncyK data junction links code directories to **existing** `D:` data. It must not be used to silently create or overwrite those directories.

Historical French and standalone documents are kept for reference; treat `docs/README_STANDALONE_014_ARCHIVE.md`, `docs/README_FR_STANDALONE_ARCHIVE.md`, `RELEASE_0_15_0_ALPHA1.md` and `MIGRATION_STANDALONE.md` as **past-release material**. For current procedures use the root README, [Installation](Installation) and [Unified EncyK Intake](Unified-EncyK-Intake).
