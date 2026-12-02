# AGENTS.md — Raindrop-GUI

Conventions partagées pour ce dépôt. Les *procédures* détaillées vivent dans la
spec et les plans (`docs/superpowers/`) ; ce fichier n'en est que la carte.

## Projet

- **Raindrop-GUI** — GUI desktop macOS pour un compte Raindrop.io Pro
  (> 5 000 bookmarks) : navigation enrichie + nettoyage de bibliothèque
  (liens morts, doublons, redirections, non-taggés).
- **Tauri 2** (shell minimal) + **sidecar Node/TypeScript** qui pilote
  Raindrop.io via le serveur MCP `@kud/mcp-raindrop-io` épinglé, exposé au
  webview en API REST locale (127.0.0.1, auth Bearer éphémère).
- **Périmètre verrouillé Phase 1** : pas d'IA (Stella/LLM → Phase 2, spec §12),
  highlights en lecture seule, Raindrop reste la seule source de vérité.
- Interface **en français**, textes externalisés (pas d'i18n, un seul
  dictionnaire : `src/i18n/fr.ts`, fusionné depuis les fichiers de domaine de
  `src/i18n/textes/` — une clé ne vit que dans un fichier, `fr.test.ts` le
  vérifie ; découpé le 2026-09-24, le fichier unique touchait le plafond).

**Avant de toucher au nettoyage, aux vues ou à l'API locale : lire
`docs/DOMAINE.md`** (vocabulaire métier), **`docs/DESIGN.md`** (apparence) et la **spec**
(`docs/superpowers/specs/2026-09-15-raindrop-gui-design.md`), qui fait foi sur
les décisions structurantes.

## Sources à consulter

- `docs/superpowers/specs/2026-09-15-raindrop-gui-design.md` — la spec. Les
  corrections contraignantes (§3) l'emportent sur toute implémentation.
- `docs/superpowers/plans/` — plans d'implémentation (3 plans séquentiels :
  sidecar → front React → shell Tauri). Chaque plan est autosuffisant.
- `docs/DOMAINE.md` — vocabulaire métier Raindrop + catégories d'analyse.
- `docs/DESIGN.md` — **la direction visuelle : fait foi sur l'apparence.** À
  lire avant de dessiner le moindre composant du front (symbolique des
  couleurs, signalétique de collection, états, densités, règles).
- `docs/SOURCES.md` — la carte de tout ce qui vit **hors** du dépôt (MCP kud
  épinglé — **archivé upstream**, son candidat de reprise évalué spec §10.1,
  API Raindrop, SDK/hono/zod). Registre des sources :
  `tools/sources_registry.py` (données) ; veille par
  `python3 tools/check_sources.py` (`--report` / `--update` / `--offline`,
  baseline `.sources-baseline.json`) — changelogs et bugs corrigés en amont.
- `docs/ROADMAP.md` — ce qu'il reste à faire. ⚠️ Vérifier `git log` avant de
  croire une case « à faire ».
- `docs/agents/` — le détail des pièges, par sujet (index :
  `docs/agents/README.md`) ; résumé en une ligne au §Traps ci-dessous.

## Build & test

- **Node ≥ 20 requis** (vérifié par le sidecar au démarrage).
- **Tests** : `npm test` (Vitest ; fake MCP in-process, réseau local simulé
  uniquement). Intégration réelle, opt-in : `RAINDROP_TEST_TOKEN=<token> npm test`.
- **Typecheck** : `npm run typecheck`. **Build sidecar** : `npm run build:sidecar`.
- **Dev sidecar** : `./scripts/dev-sidecar.sh` — lit le token Raindrop du
  **trousseau macOS** (service `raindrop-api-token`), jamais en clair.
  Enregistrement (une fois) :
  `security add-generic-password -s "raindrop-api-token" -a "$USER" -U -w`
- Aucun test n'appelle l'API Raindrop hors des tests d'intégration explicites
  (gardés par variable d'environnement, skippés sinon).

## Conventions de code

- **Taille des fichiers : lisibles et testables.** Cible **≤ 300 lignes** par
  fichier de code (tests compris), plafond dur **400** — comme le cliquet de
  StarHubTH. Un fichier qui déborde se découpe selon ses frontières
  naturelles (une responsabilité par fichier) ou se signale, il ne grossit
  pas « en attendant ».
- Une responsabilité par fichier ; les tests cohabitent avec le code qu'ils
  couvrent (`*.test.ts` voisin), un fichier de test par unité testée.

## Contraintes architecturales (non négociables, spec §3)

- `@kud/mcp-raindrop-io` **épinglé à 1.3.1** dans `package.json` — jamais de
  `npx @latest` au runtime ; spawn direct de
  `node_modules/@kud/mcp-raindrop-io/dist/index.js`.
- Le front ne connaît **que** l'API REST locale du sidecar ; aucun code MCP
  côté front. Tout tool est isolé derrière une fonction typée avec timeout par
  appel (le rebranchement direct sur l'API Raindrop ne touche pas le front).
- Analyse de nettoyage **locale au sidecar** : le tool `library_audit` et les
  filtres serveur `broken`/`duplicates` **ne sont pas utilisés** (spec §5.1).
- Sidecar bindé **127.0.0.1 uniquement**, port 0 ; token Bearer local généré
  par Tauri, jamais écrit en clair sur disque ; le token Raindrop ne transite
  jamais par HTTP ni n'apparaît dans le front.
- Toute suppression passe par la **corbeille Raindrop** ; seul le vidage de la
  corbeille est définitif (page Revue de l'action, frappe « SUPPRIMER » —
  front, plan 2).

## Traps — pièges déjà établis

Règles en une ligne ; le détail (mesures, incidents, pourquoi) est dans
`docs/agents/` — lire le fichier du sujet **avant** d'y toucher
(`docs/agents/README.md` donne lequel, et où vit chaque lot d'origine).

**API Raindrop et MCP** (`docs/agents/pieges-raindrop-api.md`)

- Une erreur tool MCP est un TEXTE préfixé `Error: `, jamais un flag
  `isError` ; le 429 y est indétectable : rate limiting **proactif**, file
  séquentielle à 550 ms (≈ 109 req/min < 120), partagée avec le MCP.
- Retry sur les **lectures seulement** (429, 5xx, échecs non HTTP), autour de
  `file.run`, jamais sur les écritures ni sur un 401/403/404.
- Pagination : 50 items max par requête (création en masse : 100) ; corbeille
  = `-99`, Tous = `0`, non classés = `-1`.
- Mettre à la corbeille en masse : source **`0`** ; `-99` ne corbeille rien
  et répond `result: true`. Un DELETE en `-99`, ou sur un signet déjà
  corbeillé, est **définitif** ; un bulk sans `ids` vise toute la collection,
  `tags: []` y retire toutes les étiquettes.
- Bulk `PUT /raindrops/{c}` AJOUTE les étiquettes, `PUT /raindrop/{id}` les
  REMPLACE.
- Un 200 n'est pas un succès d'écriture : vérifier le CORPS (`result === true`
  + champ relu) ; le champ s'appelle `link`, pas `url` ; `update_raindrop`
  n'expose pas `url` (REST direct, `sidecar/direct/raindropRest.ts`).
- `POST /raindrops/unrestore` n'existe pas : restaurer =
  `PUT /raindrops/-99 {ids, collection:{"$id": N}}`, l'origine notée par nous.
- Le paramètre `domain` du MCP ne filtre RIEN : filtrer par `domain:` dans la
  recherche, saisie normalisée (`sidecar/api/recherche.ts`).
- `/collections` ne rend que les racines (+ `/collections/childrens`) ; `/user`
  ne porte aucun compte de signets : jamais de zéro inventé, et aucun chiffre
  mesuré en dur dans l'interface (calculer sur `bookmarksCount`).
- Toute nouvelle voie d'écriture chez Raindrop (hors `deps.mcp`/`deps.direct`)
  appelle `scanner.invaliderInstantane()`.

**Code** (`docs/agents/pieges-interface.md`, `docs/agents/pieges-nettoyage.md`)

- Imports relatifs avec extension `.js` (moduleResolution nodenext).
- Tags normalisés `{name, count}` côté sidecar ; le front ne voit jamais le
  format brut.
- Un échec transport n'est pas un lien mort (→ `indeterminate`).
- Tout bouton d'action porte `btn` (ou `btn-icone`) ; toute primitive CSS
  ajustable vit dans `@layer components`.
- Pas d'ErrorBoundary : jamais de `!` sur un `find` de rendu, lire
  l'intersection cochés ∩ vivant.
- **Ne jamais commiter** : `MCP_RAINDROPIO_TOKEN`, `RAINDROP_TEST_TOKEN`,
  lockfile `sidecar.json`, `analysis.json` — tout vit dans app-data ou le
  trousseau, hors du dépôt.

**Tauri** (`docs/agents/pieges-tauri.md`)

- Commande Tauri : `async fn` + `tauri::async_runtime::spawn_blocking` (une
  `pub fn` tourne sur le thread principal et gèle la fenêtre).
- `scripts/release.py` ne fait pas de pre-release : procédure manuelle dans
  `docs/agents/pieges-tauri.md`.

**Tests** (`docs/agents/pieges-tests.md`)

- Pour toute exécution qui décide d'un commit, capturer le code de retour :
  `npm test > log 2>&1; rc=$?`, jamais `npm test | tail` (le pipeline rend
  le code de `tail`).
- Un lot n'a passé le gate qu'avec `build:app` (le cliquet COMPTE les tests) ;
  `npm test` vert ne le remplace pas, et `--skip-tests` ne sert pas à publier.
- Lancer `npm test` et `cargo test` l'un après l'autre ; un test à délai qui
  tombe : regarder la charge (`ps aux | sort -k3 -rn | head`) avant le code.
- Typecheck par les scripts npm, jamais un `npx tsc` ad hoc.
- Un mock d'`api.get` répond PAR CHEMIN ; un test de composant pose les mêmes
  providers que `main.tsx`.
- Une assertion d'absence ne vaut que si l'on a montré que l'objet devait être
  là ; un contrôle qui bascule se teste dans les deux sens ; un test se prouve
  par sabotage.

## Git

Travailler sur `main`. **Pousser uniquement quand l'utilisateur le demande.**

Terminer les messages de commit par un trailer nommant le **modèle qui a
réellement écrit le commit** — jamais un nom figé :

- Claude : `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`
  (ou `Claude Sonnet 5`, `Claude Haiku 4.5`… selon le modèle actif).
- GLM : `Co-Authored-By: GLM 5.3 <noreply@z.ai>`.

⚠️ Ce dépôt est travaillé avec **plusieurs modèles**, dont GLM via `glm.sh` (outil commun `outils-communs/bin/glm.sh`, sur le `PATH`)
(route Claude Code vers l'API z.ai : le modèle *actif* est GLM, quel que soit
l'alias `sonnet`/`opus` affiché). Vérifier quel modèle tourne avant de signer.


## Mémoire agent (mise à jour : 2026-11-14)

Contexte global, valable pour tous les projets de David :

- OpenCode est l'agent principal : MCP globaux actifs — context7, deepwiki, chrome-devtools, notion, browse, crawl4ai (14 novembre 2026 : playwright désactivé, doublon de chrome-devtools et browse ; github désactivé, gh CLI connecté en remplacement). Claude Code : 4 MCP (caveman, chrome-devtools, leann-server, rea ; caveman-cloud retiré le 14 novembre 2026) et 12 plugins (plugin playwright désactivé). 25 skills globaux dans ~/.agents/skills (copie dans ~/.claude/skills ; usage dans ce projet : section « Skills à utiliser »). Les conventions de ce projet priment sur les skills génériques.
- Préférences : travail en français ; recommandations vérifiées (installations, étoiles, réputation de la source, scans de sécurité) avant d'installer un outil ; jamais de secret en clair dans les fichiers de config (variables d'environnement uniquement, syntaxe {env:VAR}) ; diagnostic de la cause avant de corriger.
- GitHub : compte mrbabilo. Clones locaux : /Volumes/BABILODONNEES/GitHub.
- Mémoire complète : page Notion « Mémoire agent — OpenCode (David) » — https://app.notion.com/p/4149fa0959e381cd944dfe54e3838b9d

### Ce projet
- v0.1.0-pre.23. Tauri 2 (Rust, src-tauri/) + front React/TypeScript (Vite, Tailwind 4).
- Tests : Vitest + @testing-library (unitaires), @playwright/test (UI, scripts test:ui:*).
- Sidecar Node (Hono) intégrant @modelcontextprotocol/sdk et @kud/mcp-raindrop-io : l'app pilote Raindrop.io via MCP — ne pas casser ce contrat.
- Scripts npm clés : dev, build:front, build:sidecar, tauri:build, test, typecheck.

## Skills à utiliser

Noms des skills : OpenCode les lit dans `~/.agents/skills`. Claude Code les voit dans `~/.claude/skills`, sauf `brainstorming`, `writing-plans`, `test-driven-development` et `systematic-debugging`, qu'il appelle `superpowers:<nom>`. « Claude Code seul » marque un skill de plugin absent d'OpenCode. Les règles de ce fichier priment sur celles d'un skill.

- Méthode : `brainstorming` avant une fonction nouvelle, `writing-plans` avant un chantier en plusieurs étapes, `systematic-debugging` avant de corriger un bug, `test-driven-development` pour le code couvert par des tests. La spec et les plans vivent dans `docs/superpowers/`.
- `vercel-react-best-practices` : composants et hooks React du webview (`src/`).
- `modern-web-guidance` : avant d'écrire ou de modifier le HTML ou le CSS du webview : `DISABLE_TELEMETRY=1 npx -y modern-web-guidance@latest search "<2 à 5 mots>"`, puis `retrieve "<id>"` (la variable coupe la télémétrie envoyée à Google). Pas pour les API `chrome.*`, le build ni les tests.
- `browser-testing-with-devtools` : vérifier l'interface servie par Vite dans un navigateur (console, DOM, réseau).
- `accessibility` : clavier, signalétique et lecteur d'écran.

## Vérification

- `npm run typecheck` puis `npm test` (UI : `npm run test:ui`).

## Architecture

<!-- une ligne par module : rôle, point d'entrée — tenue à jour via la commande /archi -->
