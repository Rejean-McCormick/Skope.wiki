> **Skope 1.0.0-rc.1:** check `GET /api/config` for `server_release: 1.0.0-rc.1`. For missing EncyK features check `GET /api/encyk/status` and confirm `encyk/` exists in the code checkout. A refused `/api/encyk/pull` can mean an incomplete job, missing explicit confirmation, invalid 32-hex job ID, missing same-origin `Origin`, or an unreadable `D:` intake destination. The advanced EncyK Manager requires manually configured Windows data junctions and remains independent. See [Unified EncyK Intake](Unified-EncyK-Intake).

# Troubleshooting and diagnostics

## Unified launcher and diagnostic checks

> Source: `docs/UNIFIED_1_0_OPERATIONS.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Windows launchers and preflight

1. Back up old Skope/EncyK code, local ignored settings and all `D:` data/evidence. Stop running apps first.
2. Verify Python 3.12 exists at `%LOCALAPPDATA%\Programs\Python\Python312\python.exe` and a finalized index exists at `D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite`. Do **not** build a new index as an installation workaround.
3. Run `Start_Skope.cmd` from the unified root and open `http://127.0.0.1:21140`. The starter explicitly sets its `--db` path.
4. Check `GET /api/config`, `GET /api/meta`, `GET /api/diagnostics/reader`, and `GET /api/encyk/status`. Status fields indicate presence/metadata, not blanket source verification.
5. In the Skope browser, scopes and portfolio are different operations. Start batch QID collection and full-source extraction only with an explicit operator action after inspecting selection/verification.
6. For advanced EncyK Manager use **separate** `Start_EncyK_Manager.cmd`. Before using it, inspect `pwsh -File .\encyk\configure_data_on_D.ps1`; apply junctions only with reviewed data paths and backups. The launcher will refuse to run without verified junctions.

### Diagnostics and qualification

```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pytest tests -q
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pytest tests/test_encyk_unified.py tests/test_portfolio_015.py -q
```

Fixture tests do not exercise a real `D:` source. The build's own validation notes explicitly leave Windows production data, native Manager and complete orchestration qualification open. For intentional migration between working states, preserve existing job folders, source IDs and hashes; never overwrite originals.

## Server will not start

**Symptom:** missing SQLite or incompatible schema. **Check:** `--db` points to a pre-existing finalized `30_working/wikidata/*.sqlite` with `entity`, `name`, `entity_edge`, `meta` and `complete=1`. **Do not** make Skope fabricate or silently rebuild a replacement index.

**Symptom:** browsing over IPv6 `http://[::1]:21140` returns a loopback Host error. **Check:** the current Host parser mishandles bracketed IPv6 authorities; use `http://127.0.0.1:21140` until fixed.

**Symptom:** port `21140` already in use. **Check:** stop the previous local Skope/EncyK server; start one Skope browser instance. Refresh the browser after updating code.

**Symptom:** Windows launcher says Python 3.12 missing. **Check:** exact interpreter path in `Start_Skope.cmd`; either install that interpreter or consciously edit the launcher.

## Scope profile does not appear

Confirm that your JSON is a `.json` directly inside `scopes/`, not a `.template`. Click **Refresh profiles**, then inspect `/api/scope-profiles/catalog` for per-file errors. Look for duplicate keys/IDs, invalid formats, symlinks, unsupported `both` direction for batch passes, missing allowed PIDs, accepted convergence or `documented_only` geography.

## Preview has fewer nodes than expected

Read `truncated` and `preview_budget`. The HTTP preview is capped at 10,000. Also verify property filter, branch depth, direction, and the actual indexed relations. `max_entities=0` means unlimited **target inventory**, not unlimited **HTTP preview**. A completed collection is only complete within its traversal policy.

## Batch collection stops or cannot resume

`limit_reached` means the requested cap was met before complete traversal; consider reviewing/refining scope or resuming with a larger cap. `paused`/`interrupted`/`failed` may be resumable using the **same** validated recipe (except allowed budget increase). Check disk free space (minimum 2 GiB), job status and the exact 32-hex job ID.

## Extraction shows "reader missing" or "random access unavailable"

Inspect `/api/diagnostics/reader` **in the running server**. A package installed in Python 3.14 does not automatically exist in the Python 3.12 launcher. A usable `indexed_bzip2` import is necessary but insufficient: the corresponding existing QID locator and compression index must also be present. **No full-dump fallback is allowed.**

## Extraction preflight refuses the source

Read `blockers` from `/api/extract/preflight`. Possible causes: no complete inventory; QID counts differ; missing source file or verified manifest; manifest SHA-1 not explicitly verified; filename/byte-size mismatch; insufficient free space; output path outside the intended data root; missing reader or sidecar; source identity changed from a prior job. Repair only after reviewing source provenance.

## Catho campaign says no active workspace or roster invalid

Activate a valid **kristal-catho** workspace in Active Kristal. The workspace must have a valid `kristal.workspace.json` and the expected Catho recognition roster file. A generic Botany/Economics workspace does not satisfy the specialized Catho author orchestration contract.

## Identity review import fails

Check that reviewed CSV is under 55 KB; all rows to confirm have `review_decision=confirm`, a human QID, valid HTTP(S) identity URL, 15–3000 character justification, current `expected_revision` and no duplicate person/QID conflict. Validate the **exact** CSV again if it changed after dry run; affirm documentary source review. Skope cannot verify external URLs' factual content.

## Windows Explorer/clipboard buttons unavailable

`Open Results folder`, `Open Evidence Folder`, and copy-file-to-clipboard depend on running on Windows. This is a platform limitation, not failure of read-only browsing.

## What to report in a bug

Attach sanitized `server_release`, Python executable/version, test results, relevant API status/error, scope recipe (without sensitive content), job state and the **manifest IDs/hashes, not full private datasets**. Do not upload a production roster, licensed dump or secret workspace paths to a public issue.


## Portfolio enrichment problems (0.15.0-alpha.1)

**`No portfolio state`:** run `python -m skope portfolio inventory --input ... --work ...` (or `prepare`) first. `--work` points to a directory containing `portfolio.sqlite`, not the SQLite index itself.

**`Portfolio source/options changed` / `Index/source snapshot changed`:** never reuse a work folder after changing the input ZIP, `--include-metadata` setting or source index identity. Choose a **new** work directory.

**Few or zero lookup candidates:** inspect `status` and `review-candidates.csv`. Many v11 projects lack curated `fr`/`en` labels. The search is bounded and requires an already finalized compact index. Consider separate domain scopes/seeds rather than interpreting missing candidates as absent entities.

**No reviewed QID seeds:** `acquire` defaults to reviewer-attested decisions. Import documented review CSV or, **for ordinary draft data only**, explicitly use `--include-draft` after `suggest-draft`. A-Kristals are excluded from automated suggestions.

**`Verified ... source not ready` / locator missing:** `acquire` requires a configured, verified full Wikidata dump, manifest, source profile and fast-access locator. Discovery from SQLite does not create any of these assets. Do not work around the failure by claiming indexed edges are complete statements.

**Corrupted chunk / mismatched resume:** do not force reuse of a partially written or altered evidence chunk. Preserve diagnostic files, use a fresh output directory and check dump/source identity and available disk space.

**No new canonical Kristal after `propose`:** this is expected; the output is evidence for later diK reconciliation and Authoring Kit publication. See [Portfolio Enrichment](Portfolio-Enrichment).
