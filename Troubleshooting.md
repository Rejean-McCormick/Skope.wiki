# Troubleshooting and diagnostics

## Server will not start

**Symptom:** missing SQLite or incompatible schema. **Check:** `--db` points to a pre-existing finalized `30_working/wikidata/*.sqlite` with `entity`, `name`, `entity_edge`, `meta` and `complete=1`. **Do not** make Skope fabricate or silently rebuild a replacement index.

**Symptom:** browsing over IPv6 `http://[::1]:8767` returns a loopback Host error. **Check:** the 0.14.4 Host parser mishandles bracketed IPv6 authorities; use `http://127.0.0.1:8767` until fixed.

**Symptom:** port `8767` already in use. **Check:** stop the previous local Skope/EncyK server; start one standalone instance. Refresh the browser after updating code.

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
