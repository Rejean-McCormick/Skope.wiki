# Browser user interface — 1.0.0-rc.1

The local browser app at `http://127.0.0.1:21140` retains **Scopes**, **Identity batches** and the **Graph explorer**. RC1 adds **03 · EncyK Intake**, which is **not** a portfolio dashboard and not the independent advanced EncyK Manager.

## Research and graph UI

- **Active Kristal:** discover/activate a read-only workspace context. Selecting a target never starts a job or publishes data.
- **Scope catalog:** refresh and validate JSON profiles, select a pass and apply its options. The actual preview is started separately with **Calculate scope**.
- **Scope explorer:** Graph, Entities, Convergence and Manifest. Nodes/edges are bounded index-derived research data; the graph is not a geographic map.
- **QID collection / full records:** deliberate disk-backed collection and separate verified-source extraction with preflight; no unattended dump download.
- **Identity batches:** candidate ranking, review CSV, dry-run validation and guarded human-attested confirmation. The UI does not independently verify third-party documentary websites.

## New: EncyK Intake panel

- **Check:** requests `/api/encyk/status` for local code and path indicators; this is not a complete audit of the `D:` source.
- **Job ID:** enter a **completed** Skope QID collection job's 32-character lowercase hexadecimal ID.
- **Confirmation:** acknowledge that the result is a noncanonical inventory (not a Wikidata source statement).
- **Pull:** issues a JSON POST to `/api/encyk/pull` from the same-origin browser. The bundled bridge validates the completed ZIP and writes an immutable external intake receipt on `D:`. Identical repeat imports can be idempotent; changed bytes are not silently overwritten.

**The advanced EncyK Manager is still a separate Windows GUI** (`Start_EncyK_Manager.cmd`), requiring verified data junctions. The v11 Kristal portfolio flow is still **CLI only** (`Run_Portfolio_Prepare.cmd`, `python -m skope portfolio ...`).

See [Unified EncyK Intake](Unified-EncyK-Intake), [Portfolio Enrichment](Portfolio-Enrichment), [API Reference](API-Reference).
