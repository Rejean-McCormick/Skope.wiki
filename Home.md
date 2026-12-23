<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Découverte, extraction de sources structurées Wikidata, scopes et propositions; ne possède ni l’alignement canonique ni la grammaire. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Skope Wiki — 1.0.0-rc.1

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The 23 December note confirms the physical name-index route, separate from unindexed legacy entity label scans.
>
> **Version/scope: ** 1.0.0-rc.1 (unified local research candidate). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **December 7, 2026 snapshot update.** Skope 1.0.0-rc.1 retains the unified code candidate; the C2 source-first adapter distinguishes indexed discovery from actual full source evidence.

- [C2 Source Access and Evidence](C2-Source-Access-and-Evidence)
- [Architecture multilingue cible](Architecture-multilingue-cible)

**Release candidate:** `1.0.0-rc.1` (Skope `0.15.0-alpha.1` functionality + EncyK `0.14.0` code under `encyk/`). **Status: code-integrated research candidate, not yet qualified as a Windows production replacement.** The data volume, existing index and evidence remain on `D:\EncyKlopedia`; no automatic data migration occurs.

Skope provides a **local-only** research UI at `http://127.0.0.1:21140` and a Python CLI for bounded Wikidata discovery, scope exploration, QID collection, full-source extraction, identity review and v11 Kristal portfolio proposals. The bundled EncyK engine remains a distinct workflow within the same **source repository**, with a separate optional native EncyK Manager and an **explicit, noncanonical QID intake** action in the Skope browser.

> A compact-index hit, a selected QID, a ranked candidate or a portfolio proposal is **not** a verified original Wikidata statement, a validated KQ↔Q/KP↔P identity, or a canonical Kristal fact. The EncyK pull imports a **completed inventory**, not full source evidence. Publishing to diK / Authoring Kit / Médiathèque is not automatic.

## What to do

| Goal | Where to start | Boundary |
| --- | --- | --- |
| Install and launch | [Installation](Installation) · [Getting Started](Getting-Started) | Requires an already-finalized compact SQLite index |
| Understand the unified repository | [Architecture](Architecture) · [Versioning and Migration](Versioning-and-Migration) | Skope code and `encyk/` are colocated; source data remains external |
| Use Skope in the browser | [User Interface](User-Interface) · [Workflows](Workflows) | Loopback-only; no unattended collection |
| Run large QID or full JSON jobs | [QID Collection](QID-Collection) · [Full-Record Extraction](Full-Record-Extraction) | Separate, explicit operations; verified dump/locator required for full JSON |
| Import a completed QID job into EncyK | [Unified EncyK Intake](Unified-EncyK-Intake) | Explicit confirmation; noncanonical, immutable receipt |
| Launch the EncyK Manager | [Unified EncyK Intake](Unified-EncyK-Intake) · [Installation](Installation) | Requires explicitly verified Windows `D:` junctions |
| Prepare v11 Kristal enrichment | [Portfolio Enrichment](Portfolio-Enrichment) · [Portfolio CLI](Portfolio-CLI-Reference) | CLI only; no approved identity/canon writes |
| Review Catho identities | [Catho Authors Campaign](Catho-Authors-Campaign) · [Batch Identity Review](Batch-Identity-Review) | Human decisions and provenance, not publication |
| Use the API and troubleshoot | [API Reference](API-Reference) · [Troubleshooting](Troubleshooting) | Local authenticated-user context only; not a public service |

## Architecture in brief

```text
Skope browser / CLI  (skope/, scope and portfolio research)
  ├─ read-only finalized compact Wikidata index
  ├─ optional verified full-source dump/locator on D:
  ├─ Skope working jobs, extraction snapshots and review decisions
  └─ explicit /api/encyk/pull → EncyK validated external intake on D:

EncyK code/GUI (encyk/) — bundled since 1.0 RC1
  ├─ independent scope-builder/source-evidence workflows
  ├─ separate optional Windows Manager (junction preflight required)
  └─ separate reviewed source-evidence-handoff/2.0.0 contract

Kristal / diK / Authoring Kit / Médiathèque — downstream authority
  └─ NO automatic canonical writes or publication from Skope
```

## Key documents

- **Start and paths:** [Installation](Installation), [Configuration and Paths](Configuration-and-Paths), [Getting Started](Getting-Started).
- **Research:** [Scope Catalog](Scope-Catalog), [Scope Explorer](Scope-Explorer), [Geography](Geography), [Portfolio Enrichment](Portfolio-Enrichment).
- **Evidence:** [Safety and Provenance](Safety-and-Provenance), [Exports and Handoff](Exports-and-Handoff), [Data Formats](Data-Formats).
- **Maintenance:** [Versioning and Migration](Versioning-and-Migration), [Testing and Validation](Testing-and-Validation), [Known Limitations](Known-Limitations).

**Reference snapshot:** Skope code snapshot dated 2026-10-27, including `VERSION`, `SKOPE_UNIFIED_BUILD.json`, `skope/api.py`, `skope/encyk_fusion.py`, `encyk/00_system/integrations/skope_bridge.py`, release documentation and tests. Historical `0.14.x`/`0.15.0-alpha.1` instructions remain historical, not current installation instructions.
