# Known limitations and non-goals — Skope 1.0 RC1

**Status:** code-integrated release candidate, not qualified as a complete Windows / live `D:` data replacement. The preserved Skope `0.15.0-alpha.1` portfolio and EncyK `0.14.0` code are included, but separate operations and approval boundaries remain.

## Deliberate limits

- **Local only.** Skope's HTTP server is loopback-restricted and does not implement Internet-facing authentication. Do not expose the server through a proxy.
- **No automatic source acquisition.** Skope does not download an entire Wikidata dump, build a missing global compact index or generate absent source locators. Existing matching source products and manifests are prerequisites.
- **No automatic canonical publication.** Skope never autonomously writes Kristal KAs, diK approved crosswalks or an Authoring Kit publication. An EncyK QID intake receipt is noncanonical and does not constitute complete original source JSON.
- **No complete preview.** Browser previews are limited to at most 10,000 nodes; mass QID collection has separate constraints and never proves geographic occurrence.
- **No automatic identity approval.** Unique lexical matches in bounded index hits and heuristic scores are not proof. Unverified `suggest-draft` excludes `A-Kristal` but does not resolve all ambiguity.
- **No browser v11 portfolio dashboard.** The portfolio pipeline remains native CLI. The browser **does** now have an **EncyK Intake** panel, which imports a completed QID inventory after confirmation (a separate workflow).
- **No integrated production EncyK Manager UI.** `Start_EncyK_Manager.cmd` launches the existing separate GUI only after verified Windows `D:` data junctions exist; Skope browser startup does not configure them.

## Source and deployment dependencies

- The release is **code/fixture tested** only. The actual Windows interpreter, D: junctions, real Wikidata dump and fast locator, volume performance, legacy job compatibility and production dataset have not been fully qualified in the supplied source snapshot.
- Paths embedded in launchers/extraction profiles are installation-specific. The Windows launchers use a Python 3.12 executable at `%LOCALAPPDATA%\Programs\Python\Python312\python.exe`; metadata allows Python 3.11+, but that alone is not a Windows launcher compatibility guarantee.
- The compact index is discovery data, not authoritative raw statement evidence; external QID imports require their own explicit evidence validation downstream.
- The existing `contracts/scope.recipe.schema.json` is historically named and may not encode every runtime policy constraint; runtime validation governs the current implementation.
- `tests/test_density_dom.cjs` has optional third-party Node dependencies (for example `jsdom`); it is not guaranteed executable in a fresh archive without installing those tools.
- `skope/api.py` has an IPv6 Host parsing limitation for bracketed `::1`; use `127.0.0.1:21140` for predictable access.
- The local fast-access reader has trusted-source sidecar compatibility behavior; **do not** load untrusted pickle-based sidecar files.
- Extraction's documented dump/sidecar verification should not be misrepresented as a complete independent live trust-chain audit against every possible index fingerprint.

## Version and historical material

`VERSION` and `skope/api.py::SERVER_RELEASE` say **`1.0.0-rc.1`**; `pyproject.toml` says **`1.0.0rc1`**. Older validation and release notes (`0.14.x`, `0.15.0-alpha.1`) remain useful as historical references, but are not the current installation contract. Source release notes `VALIDATION_FUSION_1_0.md` explicitly leave real Windows and D: qualification open.

See [Versioning and Migration](Versioning-and-Migration), [Unified EncyK Intake](Unified-EncyK-Intake), [Testing and Validation](Testing-and-Validation), and [Safety and Provenance](Safety-and-Provenance).
