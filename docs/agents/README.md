# Consignes détaillées des agents

`AGENTS.md` (importé par `CLAUDE.md`) ne garde que les règles en une ligne.
Le détail des pièges, avec leur histoire, leurs mesures et leur pourquoi, vit
ici depuis le 2026-11-14, texte inchangé, rangé par sujet.

| Fichier | Quand le lire |
| --- | --- |
| `pieges-raindrop-api.md` | Avant de toucher au sidecar : appels MCP ou REST directs, écritures, corbeille, recherche, sauvegarde, file et reprise. |
| `pieges-tauri.md` | Avant de toucher à `src-tauri/`, au bundle, à la signature ou à `scripts/release.py`, et avant de publier. |
| `pieges-interface.md` | Avant de toucher aux composants, hooks, styles ou textes du webview (`src/`). |
| `pieges-nettoyage.md` | Avant de toucher au Nettoyage et aux analyses (scan des liens, doublons, collections vides). |
| `pieges-tests.md` | Avant d'écrire, de déplacer ou de déboguer un test, le typecheck ou le cliquet de `scripts/build_app.py`. |

## Index des lots d'origine

Les commentaires du code et les plans citent « CLAUDE.md §Traps » ou un lot
(« §Traps lot 2026-09-18 ») : chaque lot d'origine se retrouve sous son titre
exact dans les fichiers suivants. « Traps — pièges déjà établis » garde aussi
son titre dans `AGENTS.md`, avec les règles en une ligne.

| Section d'origine | Fichiers |
| --- | --- |
| Traps — pièges déjà établis | `pieges-raindrop-api.md`, `pieges-tests.md`, `pieges-interface.md`, `pieges-nettoyage.md` |
| Traps Tauri — plan 3 (2026-09-17) | `pieges-tauri.md` |
| Traps sauvegarde — lot 2026-09-18 | `pieges-raindrop-api.md`, `pieges-tests.md` |
| Traps sélection du dossier — lot 2026-09-18 | `pieges-interface.md`, `pieges-tests.md`, `pieges-tauri.md`, `pieges-raindrop-api.md` |
| Traps interface — lot 2026-09-18 (soir) | `pieges-interface.md`, `pieges-tests.md`, `pieges-tauri.md` |
| Traps filtre multi-étiquettes — lot 2026-09-19 | `pieges-raindrop-api.md`, `pieges-interface.md`, `pieges-tests.md` |
| Traps garde de sélection — lot 2026-09-20 | `pieges-interface.md`, `pieges-tests.md` |
| Traps reprise en vol — lot 2026-09-19 | `pieges-raindrop-api.md`, `pieges-tests.md` |
| Traps Nettoyage — lot 2026-09-19 | `pieges-nettoyage.md`, `pieges-tests.md` |
| Traps signalétique et clavier — lot 2026-09-19 | `pieges-tests.md`, `pieges-nettoyage.md`, `pieges-interface.md` |
| Traps collections vides — lot 2026-09-20 | `pieges-raindrop-api.md`, `pieges-tests.md`, `pieges-nettoyage.md` |
| Traps lecture et fenêtre — lot 2026-09-21 | `pieges-tauri.md`, `pieges-interface.md` |
| Traps UX/UI — audit du 2026-09-23 | `pieges-interface.md`, `pieges-tests.md`, `pieges-raindrop-api.md` |
| Traps optimisation — lot 2026-09-24 | `pieges-nettoyage.md` |
| Traps ergonomie — lot 2026-09-24 | `pieges-tests.md`, `pieges-interface.md` |
