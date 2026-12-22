<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Découverte, extraction de sources structurées Wikidata, scopes et propositions; ne possède ni l’alignement canonique ni la grammaire. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Architecture and data flow — unified Skope 1.0 RC1

> **December 7, 2026 update:** Skope 1.0.0-rc.1 retains the unified code candidate; the C2 source-first adapter distinguishes indexed discovery from actual full source evidence. See [C2 Source Access and Evidence](C2-Source-Access-and-Evidence). Dated evidence below retains its original scope.

The **Skope Python package and local browser UI** are in `skope/`; the **EncyK 0.14 engine source** is bundled in `encyk/` in the same repository. The compact index, full Wikidata dump, locator and historical evidence remain external on `D:`. Co-location is **not a single automatic research-to-publication pipeline**.

```text
Browser UI (skope/static/) + CLI (skope/cli.py)
  │ loopback-only HTTP using skope/api.py (ThreadingHTTPServer)
  ├─ db.py / scope.py / geography.py → finalized compact SQLite index (READ ONLY)
  ├─ scope_profiles.py / kristal_registry.py → local profiles + workspace manifests
  ├─ massive.py → resumable on-disk QID inventories (working data)
  ├─ extraction.py / fastio.py → original Wikidata JSON from verified source/locator
  ├─ author_campaign.py → Catho roster review and optional extraction
  ├─ reconciliation.py / reconciliation_batch.py → audited identity review
  ├─ portfolio.py ← skope portfolio CLI → v11 portfolios, evidence & proposals
  ├─ export.py → noncanonical proposals / large job plans
  └─ encyk_fusion.py → explicitly confirmed EncyK pull (noncanonical QID intake)
                         │ local server → bundled encyk/00_system/integrations/skope_bridge.py
                         └─ D:/EncyKlopedia/20_evidence/external-intake/skope/<job-id>/

Bundled encyk/0.14 source
  ├─ source/scope pipeline and verification, independently initiated
  ├─ optional EncyK Manager (Windows, verified D: junctions required)
  └─ source-evidence-handoff/2.0.0 → distinct reviewed Médiathèque handoff

Out of scope: automatic diK crosswalk approval or Authoring Kit / Kristal canon write.
```

## Main data distinctions

- The **compact SQLite index** (`entity`, `name`, `entity_edge`, `meta.complete=1`) enables discovery. It does not contain complete original Wikidata statements and references.
- A **scope preview** is capped at 10,000 displayed nodes and is neither a complete QID inventory nor an occurrence proof. Geography annotations use incomplete indexed signals.
- **Large collection** writes a working QID list. **Verified extraction** needs an independently prepared original dump and fast locator; missing components do not trigger automatic downloading or rebuilding.
- **Individual/batch identity review** stores separate human-attested working decisions and audit data. A name match is never an approved QID ↔ KQ/KP crosswalk.
- **Portfolio CLI** (`python -m skope portfolio ...`) inventories v11 Kristals, performs bounded discovery, optional non-verified draft suggestions, explicit review, verified full-source acquisition and noncanonical claim proposals. It has **no dedicated portfolio browser dashboard**.
- **EncyK Intake in the browser** is distinct from the portfolio CLI: it only imports an already **completed** Skope QID job as external, noncanonical EncyK intake after explicit confirmation. It does not promote source claims or initiate handoff.

## Trust and deployment boundaries

The HTTP server enforces loopback startup addresses and local Host/Origin checks but is not intended as a public, multi-user server. Source index, dumps, locator, external canonical Kristals and source freezes are not rewritten by Skope commands. It does write new **working jobs, receipts, local settings, evidence snapshots and review decisions** after explicit actions. The EncyK Manager is a distinct GUI launched only after Windows junction checks.

This candidate is **code/fixture qualified**, not fully verified on the actual Windows machine and complete `D:` data corpus. See [Testing and Validation](Testing-and-Validation), [Unified EncyK Intake](Unified-EncyK-Intake), [Safety and Provenance](Safety-and-Provenance).
