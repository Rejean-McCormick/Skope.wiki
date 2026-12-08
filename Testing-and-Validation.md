# Testing and validation — Skope 1.0.0-rc.1

## Independent snapshot check — V11

On 2026-12-08 the targeted `test_unesco_mt1_10_handoff.py`, `test_unesco_local_source_dossier.py` and `test_mediatheque_receipt_correlation.py` suite passed 16 tests in an isolated Linux copy. This covers those test fixtures only; actual local dump, real remote source/receiver, canonical admission and external services are not qualified.

## Unified RC qualification

> Source: `docs/UNIFIED_1_0_OPERATIONS.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Diagnostics and qualification

```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pytest tests -q
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pytest tests/test_encyk_unified.py tests/test_portfolio_015.py -q
```

Fixture tests do not exercise a real `D:` source. The build's own validation notes explicitly leave Windows production data, native Manager and complete orchestration qualification open. For intentional migration between working states, preserve existing job folders, source IDs and hashes; never overwrite originals.

## Current status

**RC1 is a code-integration candidate**, not a certified production migration. `VALIDATION_FUSION_1_0.md` reports earlier regression tests on fixtures, targeted EncyK bridge tests, and one Node workspace test. It explicitly leaves real Windows `D:` datasets, Tkinter Manager and certain optional JS tests **unqualified**. Do not reinterpret previous test counts as a fresh all-platform validation.

## Repeatable checks

From the unified repository root:

```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pytest tests -q
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pytest tests/test_encyk_unified.py tests/test_portfolio_015.py -q
```

On other platforms (for fixture-based tests only):

```bash
python -m pytest tests -q
python -m pytest tests/test_encyk_unified.py tests/test_portfolio_015.py -q
```

The unified EncyK bridge test module covers bundled code/contract discovery, explicit confirmation and job-ID validation, local `GET /api/encyk/status` and rejection of unconfirmed or missing-Origin pulls. The portfolio tests check candidate workflows without requiring the full `D:` corpus. Additional tests under `encyk/` cover source acquisition, bridge validation and its own tools; passing Skope tests does not substitute for all EncyK tests.

**This documentation update:** all **132 Skope Python tests passed** in a Linux fixture environment, including **14 targeted unified-integration and portfolio tests**. This does not prove live Windows, full-corpus or browser UI qualification.

## Runtime checks on the operator's Windows machine

1. `GET /api/config` returns `server_release: "1.0.0-rc.1"`.
2. `GET /api/encyk/status` reports expected code and contract files, with `data_root_migrated: false` and `canonical_writes_enabled: false`.
3. `GET /api/meta` confirms the already-finalized compatible compact index.
4. `GET /api/diagnostics/reader` reveals the actual process's Python and availability of verified full-source readers/locators.
5. Inspect `Start_EncyK_Manager.cmd` junction preflight before running the separate Manager.
6. Test a **new fixture/controlled QID job** and, only if authorized, a guarded noncanonical pull; never use a production QID inventory as an accidental test transaction.

No automated test run in this documentation task accessed or modified an actual `D:` volume, committed Git changes, or published a wiki remotely.
