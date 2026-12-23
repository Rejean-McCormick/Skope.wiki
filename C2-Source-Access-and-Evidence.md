<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Découverte, extraction de sources structurées Wikidata, scopes et propositions; ne possède ni l’alignement canonique ni la grammaire. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# C2 Source Access and Evidence

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The existing skope.db find/node path is the owner reader. Its normalization and the producer normalization must be reconciled; language witnesses and truncation/cutoff are explicit requirements to extend and qualify. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**December 7, 2026 snapshot review.** Skope 1.0.0-rc.1 retains the unified code candidate; the C2 source-first adapter distinguishes indexed discovery from actual full source evidence.

`skope.source_access` uses existing `db`, `scope_common` and `fastio` paths for read-only indexed Wikidata discovery and full records. Exact Wikipedia page/revision reading is adapted from EncyK V9 References.read. Indexed XML is checked against page ID, title, namespace, revision and bytes. Source metadata stays pinned during reads; the producer hashes records and documents.

Aggregated graph edges are discovery evidence only. A completed QID inventory sent via `encyk.skope-pull/1.0` is noncanonical intake, not full source evidence. JSONL reuse requires an explicit prior verified campaign; there is no sequential dump fallback or automatic index write. Semantic identity admission and publishing remain downstream owner decisions. No Windows production migration, data move or public listener follows from the unified candidate.

## Repository evidence

- `docs/SOURCE_ACCESS_C2.md`
- `README.md`
- `docs/UNIFIED_1_0_OPERATIONS.md`

Reported results come from these sources; application test campaigns were not rerun for this wiki update.
