> **RC1 workflow addition:** after a **completed** large QID collection, the local Skope browser can explicitly import its ZIP into **noncanonical EncyK external intake** using **EncyK Intake**. This is not full original-source evidence or a canonical pipeline. See [Unified EncyK Intake](Unified-EncyK-Intake).

# End-to-end workflows

## Current intake and evidence workflows

> Source: `docs/UNIFIED_1_0_OPERATIONS.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Browser EncyK Intake (noncanonical)

- Supported new routes: `GET /api/encyk/status` and `POST /api/encyk/pull` (same-origin JSON, `confirmed: true`, completed 32-lowercase-hex job ID).
- The bridge reads the completed Skope ZIP, validates its QID list, ordering, count and checksums, and writes **immutable external intake** under `D:\EncyKlopedia\20_evidence\external-intake\skope\<job-id>\` (based on `ENCYK_DATA_ROOT` when configured).
- An exact repeat can report `already_imported`; conflicting bytes are refused. This is **not** original source JSON, a frozen scope, a canonical Kristal fact, nor an automatic Médiathèque handoff.
- The separate `encyk.source-evidence-handoff/2.0.0` contract remains an independently reviewed action.

### Portfolio research and evidence

Run `python -m skope portfolio --help` or drag a v11 ZIP onto `Run_Portfolio_Prepare.cmd` for the initial review CSV. Portfolio inventory, candidate search, draft/reviewer stages, verified `acquire` and `propose` are independent steps. The compact index cannot supply original claim IDs, qualifiers or references: full claims require a pre-verified dump and ready random-access locator. No diK/Authoring Kit publication is automated. A portfolio proposal should never be treated as the output of EncyK Intake.

## A. Explore without collecting

```text
Open Skope → choose (optional) Kristal → select scope + pass
  → Apply scope settings → Calculate scope
  → inspect Entities / Graph / Convergence / Manifest → stop
```

**Output:** browser-only working preview. No automatic disk job or canonical changes.

## B. Collect a large scope's QIDs

```text
Review recipe (1 direction, explicit PIDs, no strict geography)
  → Start QID collection → inspect status / pause / resume if needed
  → completed → export selected-qids.jsonl and summary
```

**Output:** on-disk identifier inventory for the chosen traversal policy. No original statements.

## C. Extract complete source entities

```text
Completed QID job → choose installed extraction profile
  → Check sources / preflight
  → confirm verified dump + existing locator + reader + free space
  → explicit Start extraction → monitor/pause/resume
  → verify snapshot-manifest and compressed JSONL parts
```

**Output:** preserved original entity JSON and hashes, **not** certified domain truth.

## D. Review existing Catho author identities

```text
Select Catho Kristal → Check roster → explicit author campaign
  → matched / unresolved / P50 work artifacts
  → Identity batches → Analyze unresolved identities
  → inspect suggestions → optional unverified staging
  → Export review CSV → check independent sources
  → validate CSV dry run → reviewer attestation → atomic confirmation
```

**Output:** audit-backed Skope-local identity decisions. No canonical write, no automatic second extraction.

## E. Enrich many v11 Kristals (native CLI)

```text
v11 ZIP → portfolio inventory → bounded/resumable index discovery
  → optional UNVERIFIED draft seeds (never for A-Kristals), or reviewed CSV
  → full Wikidata source extraction with verified dump/locator
  → complete claim proposals + related QID discovery queue
  → separate diK reconciliation / Authoring Kit publication (NOT YET INTEGRATED)
```

**Output:** Skope working evidence and fact proposals. Not an approved crosswalk, new KP/KA or updated Kristal. [Portfolio Enrichment](Portfolio-Enrichment) and [Portfolio CLI Reference](Portfolio-CLI-Reference) describe the native subcommands.

## F. Handoff a reviewed small scope

```text
Non-truncated scope preview → export proposal ZIP
  → inspect selection + source fingerprint + staged/ contents
  → separate human-approved EncyK import/evidence workflow
```

Never use the large-scope **plan** ZIP as if it contained a complete list of entities.

Read the specific guide for each stage: [Scope Explorer](Scope-Explorer), [QID Collection](QID-Collection), [Full-Record Extraction](Full-Record-Extraction), [Batch Identity Review](Batch-Identity-Review), [Exports and Handoff](Exports-and-Handoff), [Portfolio Enrichment](Portfolio-Enrichment).
