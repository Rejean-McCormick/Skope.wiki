# Getting started — Skope 1.0 RC1

> **December 7, 2026 update:** Skope 1.0.0-rc.1 retains the unified code candidate; the C2 source-first adapter distinguishes indexed discovery from actual full source evidence. See [C2 Source Access and Evidence](C2-Source-Access-and-Evidence). Dated evidence below retains its original scope.

This walkthrough uses Skope's **local-only** browser and an already-finalized compact index. Code integration with EncyK does **not** download or migrate source data.

1. **Verify prerequisites.** Check Python 3.12 and the existing compact index at `D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite`. See [Installation](Installation).
2. **Launch locally.** Run `Start_Skope.cmd`, then open `http://127.0.0.1:21140`.
3. **Confirm versions and boundaries.** `GET /api/config` should report `server_release: 1.0.0-rc.1`. In **EncyK Intake**, check code/contract availability; `GET /api/encyk/status` does not verify the whole `D:` corpus.
4. **Explore a scope without writing evidence.** Select a scope profile, apply it, and click **Calculate scope**. Inspect Graph, Entities, Convergence and Manifest. Preview is limited and index-derived.
5. **Optionally select a Kristal workspace.** This selects read-only context; it does not automatically collect or publish a canon.
6. **Collect QIDs only when intended.** Run the separate disk-backed QID collection. Wait for a *completed* job before using its inventory downstream.
7. **Optional verified full-source extraction.** Use the extraction preflight and only start if the original dump, verified manifest and prebuilt fast locator are present and match.
8. **Optional EncyK import.** In **EncyK Intake**, enter a completed Skope QID job ID and explicitly confirm **noncanonical external intake**. This is **not** the same as full-record extraction or a handoff to Médiathèque. See [Unified EncyK Intake](Unified-EncyK-Intake).

## Native v11 portfolio research

Use `python -m skope portfolio ...` or `Run_Portfolio_Prepare.cmd` to prepare a batch of v11 Kristal projects. Research seeds, reviewer attestations, full-source acquisition and proposals are separate steps. **No dedicated browser dashboard** or automatic diK/Authoring Kit publication is included. See [Portfolio Enrichment](Portfolio-Enrichment).

## Without a production `D:` volume

The repository contains fixtures and regression tests, but not a ready-to-run full compact SQLite index for the main UI:

```bash
python -m pytest tests -q
```

**Remember:** an index graph is not an original statement; a QID inventory is not full JSON evidence; a reviewer-attested mapping is not a canonical identity crosswalk; the EncyK pull remains noncanonical.
