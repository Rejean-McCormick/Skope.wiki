# Skope — SenTient et les ressources linguistiques

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Reuse existing sources and indexes read-only; do not repeat ingestion, rebuild global SQLite or promote candidate external references. C2 remains source-first and requires owned source evidence. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**Cible candidate — 21 décembre 2026.** Découverte, extraction de sources structurées Wikidata, scopes et propositions; ne possède ni l’alignement canonique ni la grammaire.

## État actuel

1.0.0-rc.1, contrat de sources et droits; EncyK compact = découverte, raw JSON source séparé. Le parcours direct Skope→Kristalizer demeure indépendant de SenTient.

## Orientation de développement

Pour une analyse texte candidate, fournir en lecture autorisée les données structurées utiles à la compatibilité sémantique : typage, P/Q, déclarations, rangs, qualificateurs, références. Ne pas remplacer le sens d’un texte par une assertion Wikidata existante; distinguer information exprimée, hypothèse, connaissance externe. Pas d’acquisition implicite ni nouveau scan massif. Un nom ou QID proposé n’est pas homologué; toute source brute préserve identité, révision et preuve. Consulter `SOURCE_ACCESS_C2`, AGENTS et contrats de périmètre. Le raccord exact SenTient→Skope est à définir par U4, pas un endpoint livré.

## Navigation humain / IA

Le wiki résume les responsabilités; les règles d'AGENTS, pins et documents propriétaires du dépôt prévalent. Lire `docs/SENTIENT_LINGUISTIC_INTEGRATION.md` et `docs/ai/SENTIENT_LINGUISTIC_NAVIGATION.md` dans `Rejean-McCormick/Skope` (résoudre la racine via C0), puis la référence transversale `kOA-Digital-Ecosystem : docs/2-Technical-Reference/40-integration/multilingual/SENTIENT_LINGUISTIC_ARCHITECTURE.md`. Pas de modification de contrat, ni de publication/activation ni d’admission de connaissance depuis cette page. Préserver les alternatives, les statuts de preuve et la séparation des identités. SenTient strict ne recourt pas à un modèle entraîné à l'exécution; GF réel Pack 02 non encore attesté pour SenTient.

Retour à [[Home]].
