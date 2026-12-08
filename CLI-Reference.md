# Skope command-line reference — unified 1.0 RC1

The CLI reads an **existing finalized** compact SQLite index. It does not build or download that index. The `serve` command defaults to `127.0.0.1:21140`; the supplied Windows launcher inherits this default and prints the same port. Do not confuse either with the separate EncyK Manager. Inspect the actual terminal URL. See [Installation](Installation), [API Reference](API-Reference) and [C2 Source Access and Evidence](C2-Source-Access-and-Evidence).

## Scope commands

Run from the repository root in its Python environment. `--db` overrides `SKOPE_DB` and the configured default. The following are parser declarations, not a guarantee that an index or data profile exists.

| Command | Required inputs | Optional inputs / behavior |
|---|---|---|
| `meta` | — | `--db`; reports compact-index metadata |
| `preview` | `--recipe FILE` | `--db`; bounded exploration |
| `export` | `--recipe FILE --out FILE` | `--db`, `--scope-key`, `--guidance`; writes working noncanonical ZIP |
| `serve` | — | `--db`, `--kristal`, `--recipe`, `--guidance`, `--host`, `--port`; keep host loopback |

```bash
python -m skope meta --db INDEX.sqlite
python -m skope preview --db INDEX.sqlite --recipe fixtures/demo.recipe.json
python -m skope export --db INDEX.sqlite --recipe fixtures/demo.recipe.json --out proposal.zip
python -m skope serve --db INDEX.sqlite --host 127.0.0.1 --port 21140
```

Use a new output path: `export` writes bytes to the requested destination and does not itself provide an overwrite guard. The sample root must exist in the index. The export reports `working_non_canonical`, `raw_evidence_included: false`.

## Portfolio (v11) workflow

All commands below are invoked as `python -m skope portfolio COMMAND ...`. The working directory is separate from source Kristals. Do not stage an unverified candidate as a canonical crosswalk.

| Subcommand | Required flags | Additional flags / defaults |
|---|---|---|
| `inventory` | `--input --work` | `--include-metadata` |
| `prepare` | `--input --work --db --review-out` | `--max-queries 25000 --limit 8`, `--suggest-draft` |
| `status` | `--work` | — |
| `discover` | `--work --db` | `--max-queries 1000 --limit 8` |
| `suggest-draft` | `--work` | Unverified draft seeds |
| `review-csv` | `--work --out` | — |
| `approve-review` | `--work --csv` | Stage explicitly documented decisions |
| `export-seeds` | `--work --out` | `--include-draft` (explicit opt-in) |
| `acquire` | `--work --db --profile --out` | `--batch-size 200`, `--max-batches`, `--include-draft` |
| `propose` | `--work --evidence --out` | `--max-claims 1000000`, `--include-draft` |

The workflow distinguishes inventory, indexed discovery, human review, seed selection, full-source acquisition and proposals. A seed is not a source record. `acquire` requires the verified fast locator and source evidence configuration; do not substitute a full-dump scan when indexed access fails. `propose` does not write canon. Use [Portfolio Enrichment](Portfolio-Enrichment) for the review process and `--help` for exact invocation.

Source: `skope/cli.py`, `skope/portfolio.py`, `docs/SOURCE_ACCESS_C2.md`. Static inspection of the December 7 snapshot; no data acquisition, API calls or CLI commands executed for this page.
