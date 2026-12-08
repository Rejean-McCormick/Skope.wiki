> **Current deployment (Skope `1.0.0-rc.1`):** the repository also contains bundled `encyk/` source. The actual data and evidence still reside outside the code checkout on `D:\EncyKlopedia`. The optional `Start_EncyK_Manager.cmd` requires explicitly verified junctions to that existing data. See [Unified EncyK Intake](Unified-EncyK-Intake) and [Installation](Installation).

# Configuration and filesystem paths

## Current unified layout and authoritative configuration

> Source: `docs/UNIFIED_1_0_OPERATIONS.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Current version and layout

- `VERSION = 1.0.0-rc.1`, `pyproject.toml` has PEP 440 `1.0.0rc1`, and `skope/api.py` reports `SERVER_RELEASE = "1.0.0-rc.1"`.
- Skope research features originate from `0.15.0-alpha.1` and run under `skope/` (browser, API, CLI, portfolio).
- EncyK `0.14.0` source and its contracts now reside under `encyk/`; this does **not** automatically create/migrate a data root.
- Existing source dump, compact index, verified manifests, fast locator, jobs and evidence are external under `D:\EncyKlopedia` or a deliberately configured equivalent.

### Source-of-truth files

`AGENTS.md`, `SKOPE_UNIFIED_BUILD.json`, `VERSION`, `pyproject.toml`, `skope/api.py`, `skope/encyk_fusion.py`, `skope/cli.py`, `skope/portfolio.py`, `encyk/00_system/integrations/skope_bridge.py`, `encyk/00_system/contracts/skope-pull/1.0.0/README.md`, `encyk/00_system/contracts/source-evidence-handoff/2.0.0/README.md`, `tests/test_encyk_unified.py`, `VALIDATION_FUSION_1_0.md`.

**Historical files:** `RELEASE_0_15_0_ALPHA1.md`, `MIGRATION_STANDALONE.md`, `docs/README_STANDALONE_014_ARCHIVE.md`, `docs/README_FR_STANDALONE_ARCHIVE.md` and `docs/MIGRATION_SKOPE_ARKETYPE.md` record earlier states and must not override this RC1 guide.

## Default deployment

| Component | Source / default | Access intent |
| --- | --- | --- |
| Code repository | `C:\mycode\Skope` | Code and scope JSON |
| Main launcher | `Start_Skope.cmd` | Starts Python 3.12 server on `127.0.0.1:21140` |
| Scope catalog | `<repo>/scopes/*.json` | Validated read of JSON; refreshed in UI |
| Extraction profiles | `<repo>/config/extraction-profiles/*.json` | Read-only profile definitions |
| Workspace settings | `<repo>/config/kristals.local.json` | Local, gitignored selection/paths; written only on user action |
| Kristal discovery | `C:\mycode\Kristal\locals` | Read `kristal.workspace.json` manifests |
| Compact index | `D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite` | **Read only** |
| Dump | `D:\EncyKlopedia\10_sources\wikidata\dumps\current\...json.bz2` | Existing source, **read only** |
| Fast locator and sidecars | `D:\EncyKlopedia\30_working\wikidata-fast` (with compatibility fallback) | Existing access aids, not rebuilt by Skope |
| QID jobs | `D:\EncyKlopedia\30_working\skope-large-scopes/<job>` | New working files |
| Extraction jobs | `D:\EncyKlopedia\30_working\skope-extractions/<job>` | New working files |
| Full-record evidence | `D:\EncyKlopedia\20_evidence\scope-snapshots/<scope>/wikidata-*` | New evidence snapshots |
| Portfolio working state | `--work` argument (`portfolio.sqlite`, CSV, cached lookup and outputs) | New local files only, never a source corpus write |
| `Run_Portfolio_Prepare.cmd` default | `<repo>/portfolio-work` | First-pass working CSV/state; choose another path for large jobs |
| Identity decisions | `D:\EncyKlopedia\30_working\skope-reconciliation/<job>` | Separate reviewer decisions and reports |

**Important:** paths in the bundled extraction profiles refer to a specific historical dump (`wikidata-20260922-all.json.bz2`) and manifest. They are *configuration examples*, **not proof that that dump exists on another installation**. Adapt profiles in a controlled manner only after matching the verified local source.

**Portfolio prerequisites:** the existing compact index is used for discovery, while the already verified full dump and fast locator are needed for `skope portfolio acquire`. An installed extraction profile chooses that source; its filename/domain label does not filter the portfolio. Portfolio state pins the input source and index identity; change either and use a **new** work folder.

## Overrides

- `SKOPE_DB` is the default database for `python -m skope` unless `--db` is explicitly supplied.
- The bundled launcher uses an explicit `--db` value, which takes precedence over `SKOPE_DB`.
- `KRISTAL_LOCALS_ROOT` changes the default scan root before server startup.
- `--kristal <folder>` selects an initial workspace for CLI/scripted starts; selection is also possible in the UI.
- `--host` must be `127.0.0.1`, `localhost`, or `::1`; `--port` defaults to `21140`.

## Data-root contract for large jobs

QID collection and extraction derive their data root from the index location. For those workflows, the SQLite file must reside under a directory literally named `30_working/wikidata`. Simply passing any arbitrary test `.sqlite` path may allow a read-only preview but **will not** satisfy their working-directory checks.

Do not put secrets or private workspace paths into the committed scope profile library. No complete production corpus is bundled with Skope.
