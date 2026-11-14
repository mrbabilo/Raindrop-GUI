# Pièges — Tauri, shell Rust, bundle et publication

Déplacé d'`AGENTS.md` le 2026-11-14, texte inchangé. Chaque titre de
section reprend celui du lot d'origine (les commentaires du code et des
plans citent « CLAUDE.md §Traps … ») ; l'index de tous les lots est dans
`docs/agents/README.md`.

Shell Tauri 2 (`src-tauri/`), cycle de vie du sidecar, origine réelle du webview, bundle, signature, DMG et publication des pre-releases. À lire avant de toucher à `src-tauri/`, `scripts/build_app.py`, `scripts/release.py` ou `scripts/preparer-ressources.sh`, ou avant de publier.

## Traps Tauri — plan 3 (2026-09-17)

- **Une commande Tauri `pub fn` (non `async`) tourne sur le thread
  principal** — prouvé dans les sources : `tauri-macros` (`body_blocking`)
  l'appelle en ligne, et le délégué wry est invoqué par WebKit sur le main
  thread, sans relais. Un appel bloquant gèle la fenêtre. Toujours
  `async fn` + `tauri::async_runtime::spawn_blocking`, et `State<'_, T>`
  n'étant pas `Send`, récupérer l'état via `AppHandle` **dans** la closure.
- **`resource_dir()` rend `UnknownPath` hors LaunchServices** (lancement
  direct du binaire depuis un Terminal) : repli sur la dérivation depuis
  `std::env::current_exe()` (`Contents/MacOS/<bin>` →
  `Contents/Resources/<r>`), jamais de `.expect()`.
- **SIGTERM ne passe pas par `RunEvent::Exit`** — tao ne pose pas de
  handler : le processus meurt sans exécuter l'arrêt (sidecar orphelin).
  Handler `libc::signal` réduit à un store atomique (NI verrou NI
  allocation NI panique dedans), fil observateur qui rejoue le même arrêt
  que ⌘Q. ⌘Q, lui, passe bien par `RunEvent::Exit`.
- **`std::process::Child` n'a pas de `Drop`** : remplacer un enfant sans
  `arreter()` + `wait()` fabrique un zombie que `kill -0` voit vivant.
- **Le webview `tauri://localhost` PEUT joindre `http://127.0.0.1:<port>`**
  (mesuré, 200) — mais un `tauri dev` ordinaire n'exerce JAMAIS ce chemin :
  il sert le front depuis Vite (`http://localhost:5173`). Pour l'origine
  réelle en dev : retirer `devUrl` du conf **ET** `--no-dev-server` — les
  deux, l'un sans l'autre ne suffit pas.
- **Une app lancée du Finder/launchd n'a pas `node` dans son PATH** (mesuré :
  `/usr/gnu/bin:/usr/local/bin:/bin:/usr/bin:.` contre
  `/opt/homebrew/bin/node`) — sonder le PATH hérité puis les candidats
  connus. Et `USER` peut être absent → repli sur le nom du dossier HOME.
- **`window.__TAURI__` n'existe pas par défaut** (Tauri 2 :
  `withGlobalTauri: false`) — soit l'activer temporairement pour une sonde,
  soit importer de `@tauri-apps/api`.
- **`beforeDevCommand` voit `TAURI_ENV_PLATFORM`** : couper le proxy Vite
  sous cette variable (`vite.config.ts`), sinon `tauri dev` se bloque 10 s
  sur un lockfile que le shell Rust n'a pas encore écrit.
- **Tarballs nodejs.org : le préfixe des membres INCLUT la plateforme**
  (`node-v22.23.0-darwin-arm64/bin/node`, pas `node-v22.23.0/…`) et bsdtar
  exige **`-C <dir>` AVANT le membre** — après, il lit `-C` comme un nom de
  membre. Vérifier SHASUMS256 **avant** extraction (`sha2`, pas `shasum`
  qui dépend du CLT).
- **Cycle de vie sidecar sous Tauri** : un sidecar survivant est TERMINÉ,
  pas réutilisé (le token local régénéré le ferait répondre 401 partout) ;
  effacer le lockfile avant `attendre_port` (sinon le port du mort est lu
  comme neuf) ; attendre `mcp: "connected"` (sonde `/api/health`, curl
  système, token en header — jamais en URL/argv de log) avant de rendre
  « prêt » au webview.
- **Le binaire du bundle porte le nom du crate** (`raindrop-gui`), pas le
  `productName` ; les ressources atterrissent sous
  `Contents/Resources/ressources/` (conf : `bundle.resources:
  ["ressources/**/*"]`, assemblées par `scripts/preparer-ressources.sh`).
- **Signature ad-hoc** : Gatekeeper met en quarantaine au premier lancement
  (`xattr -dr com.apple.quarantine`), et macOS redemande l'accès trousseau
  à CHAQUE rebuild (nouvelle signature) — le dialogue peut surgir derrière
  la fenêtre. Un test réel du trousseau doit sauver le token en mémoire
  avec restauration par `trap`, et l'absence de token rend `Ok(None)`
  (état normal du premier lancement), jamais une erreur.
- **Cliquets et écrans** : le cliquet de `scripts/build_app.py` COMPTE les
  tests depuis son ré-armement (voir la trap du lot multi-étiquettes, mise à
  jour le 2026-09-23) ; tout écran d'amorçage doit avoir une ISSUE
  (« Réessayer » passe par une commande qui REJOUE la séquence — relire
  l'état mémorisé rendrait la même panne à jamais ; « Saisir un autre
  jeton » sinon un jeton refusé enferme, il est déjà au trousseau).

## Traps sélection du dossier — lot 2026-09-18

- **`tauri build` échoue au DMG si un volume DMG est resté monté** d'un build
  précédent interrompu (`bundle_dmg.sh` → « failed to run »). Le `.app`, lui,
  est déjà produit : ce n'est pas une régression du code. `hdiutil info`,
  puis `hdiutil detach /Volumes/dmg.XXXXXX -force`, et relancer.

## Traps interface — lot 2026-09-18 (soir)

- **`scripts/release.py` ne sait PAS faire de pre-release** : il lit la version
  de `tauri.conf.json` (`0.1.0`), poserait donc le tag **`v0.1.0`**, appelle
  `gh release create` **sans `--prerelease`**, et son prompt est interactif
  (inutilisable depuis un agent). Les `v0.1.0-pre.N` ont été faites à la
  main. Republier : `git tag -f`, `git push -f origin <tag>`,
  `gh release upload --clobber`, **et le dire dans les notes** — remplacer des
  binaires en silence laisse une copie défectueuse circuler sous le même nom.
  Procédure complète d'une pre : `scripts/build_app.py` (tests inclus) →
  zip au `ditto -c -k --sequesterRsrc --keepParent` + copie du dmg →
  **copier les DEUX dans `bundles/`** (archive locale ignorée de git —
  raté pour pre.18 le 2026-09-22, publiée sans y passer) → tag + push du
  tag → `gh release create <tag> <zip> <dmg> --prerelease --notes-file`.
- **`navigator.onLine` vaut `true` sous `tauri://localhost`** (mesuré le
  2026-09-19 par une sonde dans la vraie fenêtre). L'hypothèse séduisante —
  react-query met en pause ses requêtes quand il se croit hors ligne, ce qui
  produirait exactement un « pending » éternel — est donc FAUSSE ici. Le
  `networkMode: "always"` posé sur le QueryClient reste juste par principe
  (notre API est locale, `navigator.onLine` parle d'Internet), mais il ne
  corrige pas ce défaut-là : ne pas l'invoquer comme cause.
- **Pour reproduire la VRAIE origine `tauri://localhost`** : retirer `devUrl`
  ET `beforeDevCommand` du conf, puis `npx tauri dev --no-dev-server`. Sans
  console accessible, instrumenter `dist/index.html` d'une sonde qui `fetch`
  un petit serveur local — c'est le seul canal pour lire ce que voit le
  webview. L'amorçage prend 9 à 16 s en build debug : une sonde posée à 6 s
  ne trouve pas encore `<main>`.

## Traps lecture et fenêtre — lot 2026-09-21

- **`data-tauri-drag-region` ne traîne RIEN sans `core:window:allow-start-dragging`.**
  Le script `drag.js` du plugin window est injecté inconditionnellement et
  appelle `plugin:window|start_dragging` au mousedown — mais `core:default`
  n'inclut PAS cette permission (lu dans les sources du crate 2.11.5 ;
  `core:window:default` porte `allow-internal-toggle-maximize`, pas
  `start-dragging` — le double-clic maximiserait, le simple clic ne traîne
  pas). L'`invoke` refusé est une promesse sans lecteur : aucun message
  nulle part. Ajouté à `capabilities/default.json` ; preuve runtime : sonde
  dans `dist/index.html` qui invoque `plugin:window|start_dragging` et poste
  le verdict à un récepteur local (app debug à l'origine réelle) —
  `DRAG-OK` après ajout.
