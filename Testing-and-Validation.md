# Testing and validation

## Reproducing the Python suite

```bash
python -m pip install -e '.[test]'
python -m pytest tests -q
```

For the analyzed 0.14.4 ZIP, the Python suite completed with **118 passed** in the analysis environment. This covers fixture-based index querying, scope/campaign validation, server behavior, author workflows, reconciliation transactions and extraction simulation. The test result must **not** be misrepresented as exercising the real data volume or a complete long-running production extraction.

## JavaScript validation

```bash
node --check skope/static/app.js
# Repeat node --check for each skope/static/*.js
node tests/test_workspace_ui_0142.cjs
```

All **11** `skope/static/*.js` files passed `node --check` in the analysis environment; `tests/test_workspace_ui_0142.cjs` also passed.

**Separate graph simulation:** `tests/test_density_dom.cjs` requires `jsdom` and `@napi-rs/canvas`. In the analysis environment this test **could not start because `jsdom` was not installed**. Do not count it as passed. It is a DOM/Canvas simulation, not a complete Windows GUI validation.

## What is still unverified

- Access to the original multi-gigabyte index and dump on `D:`.
- Real locator/sidecar compatibility, backend throughput and free-space behavior.
- Full end-to-end Windows browser UX for large campaigns and data extraction.
- Live source-specific results for the Catho unresolved roster or Botany selection.
- Any online documentary source verification (not implemented by Skope).

## Release-specific notes

The archive's `VALIDATION_0_14_4.md` reports 118 Python tests and a static Chromium preview, while explicitly stating that real Windows/D: validation was unavailable. Source inspection and new local fixture tests corroborate the general test result, **not** an actual Wikidata dataset run.

## Useful checks before release

1. `python -m pytest tests -q` and JavaScript syntax checks.
2. `GET /api/config` should report `server_release: "0.14.4"`.
3. `GET /api/scope-profiles/catalog` should show five bundled valid profiles without errors.
4. `GET /api/meta` should confirm a finalized, compatible index.
5. `GET /api/diagnostics/reader` should show the actual server interpreter and source/locator situation.
6. On a **copy/test environment**, exercise controlled pause/resume and reviewed-CSV refusal paths before a production run.

See [Troubleshooting](Troubleshooting) and [Versioning and Migration](Versioning-and-Migration).
