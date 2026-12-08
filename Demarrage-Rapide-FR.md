# Skope quick start — legacy French URL (English content)

This historical page URL is preserved for old links. Current instructions are in [Getting Started](Getting-Started) and [Installation](Installation).

1. Back up the existing code, use Python 3.12 for the supplied `.cmd` launchers, and verify the **existing** finalized compact index at `D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite`.
2. Run `Start_Skope.cmd` in the unified repository and open `http://127.0.0.1:21140`.
3. Verify `GET /api/config` reports `1.0.0-rc.1`, then use the scope catalog to calculate a **bounded read-only preview**.
4. Start QID collection only after inspecting its selection policy. A completed QID job is not full original Wikidata evidence.
5. Full-record extraction requires a verified original dump, manifest and prebuilt fast locator. No source download or index rebuild runs automatically.
6. An optional EncyK Intake import explicitly consumes a completed QID job into **noncanonical** intake; see [Unified EncyK Intake](Unified-EncyK-Intake).

Do not launch the separate advanced EncyK Manager until its existing `D:` junctions have been explicitly reviewed.
