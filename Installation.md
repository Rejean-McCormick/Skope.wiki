# Installation and prerequisites — 1.0.0-rc.1

This is the integrated source candidate, not a certified Windows production replacement. `VERSION` and server release declare `1.0.0-rc.1`; packaging uses `1.0.0rc1`. The Skope research baseline is `0.15.0-alpha.1`; EncyK `0.14.0` is bundled under `encyk/`. The data volume, completed index, source dumps, manifests, locators, jobs and evidence are not part of the code archive.

## 1. Prepare the local source and data

- Stop both applications; back up old source, ignored settings and data/evidence. Preserve the existing data layout. Do not create a new index as an installation workaround.
- Core package metadata allows Python 3.11+; the supplied Windows starters specifically use `%LOCALAPPDATA%\Programs\Python\Python312\python.exe` (3.12).
- The default Windows index is `D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite`. Use a configured equivalent if required. Full-source retrieval additionally requires the existing matching dump, manifest and fast random-access locator; installing `indexed_bzip2` alone is insufficient.

```text
<Skope repository root>/
  Start_Skope.cmd                 # local browser/API, port 21140
  Start_EncyK_Manager.cmd         # optional separate GUI, junction preflight
  Run_Portfolio_Prepare.cmd       # v11 portfolio candidate preparation
  skope/                          # research UI/API/CLI
  encyk/                          # bundled EncyK code
  scopes/                         # scope recipes
  config/                         # extraction profiles
D:/EncyKlopedia/                  # external data/evidence
```

## 2. Install and start Skope

From the unified source root (the snapshot path is `C:\mycode\Skope\Skope`):

```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pip install -e ".[fast,test]"
.\Start_Skope.cmd
```

The supplied starter sets the database path and starts the loopback UI at `http://127.0.0.1:21140`. For a different index use the explicit `python -m skope serve` CLI, documented in [CLI Reference](CLI-Reference).

## 3. Preflight before collecting anything

Check `GET /api/config`, `/api/meta`, `/api/diagnostics/reader` and `/api/encyk/status`. These checks report presence/configuration and bounded diagnostics, not blanket source verification. Scope exploration, disk-backed QID collection, EncyK Intake and portfolio acquisition are separate workflows. Review the selected scope and verified source profile before starting jobs. If full-source access cannot be verified, do not fall back to a full dump scan or assume the compact index contains original claims.

## 4. Optional EncyK Manager (separate GUI)

From the same root, inspect the junction configuration before applying anything:

```powershell
pwsh -File .\encyk\configure_data_on_D.ps1
# Only after reviewing existing data directories and backups:
pwsh -File .\encyk\configure_data_on_D.ps1 -Apply
.\Start_EncyK_Manager.cmd
```

The Manager launcher refuses to run without the expected junctions. Launching Skope does not create these junctions or migrate data. See [Unified EncyK Intake](Unified-EncyK-Intake).

## 5. Portfolio and development

`Run_Portfolio_Prepare.cmd "C:\path\to\Kristals-v11.zip"` prepares a working candidate CSV using the pre-existing compact index. Nothing canonical is written. Use [Portfolio CLI Reference](Portfolio-CLI-Reference) for review, acquisition and proposal stages.

Fixture tests can run without the Windows data volume:

```bash
python -m pip install -e '.[test]'
python -m pytest tests -q
```

On Windows, run tests with the same interpreter as the launcher. Local fixture success does not qualify an actual data installation, full-source acquisition or browser integration. Windows folder/clipboard features and installed extraction profiles may be platform-specific.

**Source basis:** `docs/UNIFIED_1_0_OPERATIONS.md`, `Start_Skope.cmd`, `pyproject.toml`, `skope/cli.py`. See [Configuration and Paths](Configuration-and-Paths) and [C2 Source Access and Evidence](C2-Source-Access-and-Evidence).
