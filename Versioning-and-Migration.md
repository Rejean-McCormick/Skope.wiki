# Versions, history and migration

**Current code snapshot:** standalone **Skope 0.14.4** (`VERSION`, server constant and Windows launcher). Historical materials are included so maintainers can understand compatibility and safe overlays.

| Version | Main milestone | Migration implication |
| --- | --- | --- |
| 0.13.x integrated | Skope embedded in EncyK pipelines | Historical code/data contract; not the current standalone runtime |
| 0.14.0 | Standalone split from EncyK checkout | Own `skope/` package and scope library; uses existing data files |
| 0.14.1 | One launcher + selectable local Kristal | Remove obsolete Catho-specific launcher; keep local settings and data |
| 0.14.2 | Scope Explorer overlay/dashboard | UX-only overlay; existing graph and acquisition workflows retained |
| 0.14.3 | Individual identity reconciliation | Separate review database and audit; no source roster mutation |
| 0.14.4 | Batch identity triage and research navigation | Rank, stage unverified proposals, export reviewer CSV, attest + atomic commit |

## Safe upgrade procedure

1. Stop old server(s) using port `8767`.
2. Preserve data on `D:` and local/ignored settings on `C:`.
3. Extract updated standalone code into `C:\mycode\Skope` (not an EncyK code checkout), merging code files as intended.
4. Use **only** `Start_Skope.cmd`; remove obsolete `Start_Skope_Catho.cmd` *if present*.
5. Restart Python and hard refresh the browser (`Ctrl+F5`).
6. Check `/api/config`, `/api/scope-profiles/catalog`, `/api/meta` and `/api/diagnostics/reader`.
7. Test on fixtures before starting long work; no data migration or full dump scan is implied by upgrade.

## Compatibility contract

Skope owns `skope/fastio.py` and `skope/scope_common.py`, but **consumes** historical EncyK compact SQLite and sidecar formats. Compatibility means it reads supported, already-prepared formats; it does **not** promise to create them. Historical on-D QID job/evidence locations are retained.

## Release hygiene recommendation

For the next tag, align `pyproject.toml`, `README.md`, `README_FR.md`, `VERSION` and API release constant. Document migration checks explicitly, without modifying existing evidence. See [Known Limitations](Known-Limitations).
