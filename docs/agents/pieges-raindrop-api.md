# Pièges — API Raindrop, MCP, recherche, sauvegarde et file

Déplacé d'`AGENTS.md` le 2026-11-14, texte inchangé. Chaque titre de
section reprend celui du lot d'origine (les commentaires du code et des
plans citent « CLAUDE.md §Traps … ») ; l'index de tous les lots est dans
`docs/agents/README.md`.

Contrat réel de l'API Raindrop et du MCP `@kud/mcp-raindrop-io` 1.3.1 (ce que la doc ne dit pas, ce qui a été mesuré), pagination et cohérence de la sauvegarde, opérateurs de recherche, file séquentielle et reprise des lectures. À lire avant de toucher à `sidecar/` (MCP, `direct/`, `backup/`, `api/`).

## Traps — pièges déjà établis

- **`update_raindrop` n'expose pas `url`** (v1.3.1, vérifié dans le code
  compilé) : la correction d'URL des redirections passe par un appel REST
  direct (`sidecar/direct/raindropRest.ts`).
- **Le 429 est indétectable via MCP** : `raindropFetch` aplatit toute erreur
  HTTP en `Error: failed to …`. Rate limiting **proactif** uniquement — file
  séquentielle espacée de 550 ms (≈ 109 req/min < 120), retry réseau sur les
  lectures seulement, jamais sur les écritures. **Borne (relu 2026-09-16)** :
  l'API *expose* `X-RateLimit-Limit/Remaining/Reset` — lisibles seulement par
  `sidecar/direct/raindropRest.ts`, jamais à travers le MCP. Ne pas s'en servir
  pour desserrer la file : elle est partagée avec les appels MCP, qui restent
  aveugles. (La doc s'auto-contredit : tableau `RateLimit-Remaining`, exemple
  429 `X-RateLimit-Remaining` — lire les deux.)
- **Une erreur tool MCP est un TEXTE préfixé `Error: `**, pas un flag
  `isError` — parser le premier bloc de contenu, ne jamais se fier au statut.
- **Pagination : 50 items max par requête** (création en masse : **100**
  objets max) ; corbeille = collection `-99`, Tous = `0`, non classés = `-1`.
- **`bulk_raindrops` delete : `collection_id` est la SOURCE, pas la
  destination** (v1.3.1, lu dans le compilé) : le tool frappe
  `DELETE /raindrops/{collection_id}` — « 0 » (Tous) met à la corbeille ;
  **`-99` ne corbeille RIEN** : il chercherait les ids DANS la corbeille,
  n'y trouve rien, et répond `result: true` quand même — un succès inventé
  que l'aplatissement MCP rend indétectable. Défaut réel du 2026-09-20 :
  deux doublons « corbeillés » restés intacts, sans la moindre erreur, et
  le `ResultatDedupe` (`echecs`…) n'étant jamais rendu au front, rien ne
  pouvait le dire. Le test affirmait `-99` : il verrouillait le défaut.
  Règle : en écriture en masse, la source de suppression est `0` — la
  corbeille n'est une collection que pour LIRE (-99) et RESTAURER (§4.2).
- **Tags au format brut** : l'API renvoie `{_id, count}` → normaliser en
  `{name, count}` côté sidecar ; le front ne voit jamais le format brut.
- **`POST /raindrops/unrestore` N'EXISTE PAS** — 404 vérifié en réel le
  2026-09-16 (contrôle négatif : une route inventée répond pareil, les routes
  documentées répondent 200). `sidecar/direct/raindropRest.ts` l'appelle
  pourtant : **ce code ne peut pas marcher en production**, son test ne vérifie
  que l'URL sur un `fetch` mocké. Seule voie :
  `PUT /raindrops/-99 {ids, collection:{"$id": N}}` — **une destination est
  obligatoire**. Et la corbeille **ne garde pas l'origine** (vérifié : à la mise
  en corbeille `collectionId` → `-99`, `removed` → `true`, rien d'autre) :
  restaurer « à l'origine » suppose que **nous** ayons noté la collection
  d'avant (spec §4.2).
- **Un 200 n'est pas un succès d'écriture Raindrop** (sondé en réel le
  2026-09-22) : `PUT /raindrop/{id}` documente `link`, pas `url` — envoyer
  `{url}` répond `result: true` en IGNORANT le champ, signet inchangé (le
  bouton « Remplacer par l'URL finale » « fonctionnait » : la ligne
  disparaissait, l'URL n'était jamais corrigée). Toute écriture REST directe
  vérifie le CORPS (`result === true` + champ relu égal à ce qu'on a envoyé),
  jamais le seul statut HTTP. Même classe que le succès inventé du `-99`.
- **`PUT /raindrops/{c}` (bulk) AJOUTE les étiquettes, `PUT /raindrop/{id}`
  les REMPLACE** — doc officielle relue le 2026-09-23 (`raindropio/
  developer-site`, `v1/raindrops/multiple.md`). Le dépôt affirmait l'inverse
  pour le bulk ; la route d'union du glisser-déposer reste juste (elle passe
  par l'update par item). Trois pièges du bulk, refusés par le zod de
  `/api/raindrops/bulk` : **sans `ids`**, il vise TOUTE la collection (0 = la
  bibliothèque) ; **`tags: []`** y retire toutes les étiquettes ; un
  **DELETE en `-99`** supprime DÉFINITIVEMENT (« permanently removed »).
  Même règle pour un `delete_raindrop` sur un signet DÉJÀ corbeillé :
  définitif — `corbeilleEnMasse` et `DELETE ?from=-99` le refusent.
- **Le paramètre `domain` du MCP ne filtre RIEN** — ne jamais le lui passer
  (vérifié en réel le 2026-09-17) : `searchRaindrops` l'envoie en paramètre
  d'URL (`/raindrops/0?domain=…`), or l'API Raindrop n'a pas ce paramètre,
  elle l'ignore. Sonde : 12 210 items avec comme sans. Le filtrage par
  domaine n'existe que dans la **recherche**, et l'opérateur **ne pardonne
  rien** : `domain:youtube.com` → 64, mais `domain:youtube` → 0,
  `domain:YouTube.com` → 0 (casse), `domain:"www.youtube.com"` → 0 — zéro
  **sans erreur**, soit un écran vide inexplicable. Les guillemets sont
  sans effet (64 avec comme sans) et protègent des espaces. Les termes
  s'**intersectent** : `#webdesign` 1713 + `domain:youtube.com` 64 → 1.
  `link:` (76) est plus large — il lit l'URL entière ; `site:` n'existe pas
  (0). **Corrigé** dans `sidecar/api/recherche.ts` (normalisation de la
  saisie puis composition dans `search`) ; le paramètre mort est retiré des
  arguments du tool.
- **`cache` et `broken` arrivent dans la réponse de liste** (vérifié le
  2026-09-16) : la copie permanente Pro (`cache.status === "ready"`) et le
  verdict serveur sont **gratuits** dans le snapshot, sans requête par item.

## Traps sauvegarde — lot 2026-09-18

- **Le tri `created` ascendant ne protège que des CRÉATIONS.** Une création
  porte `created = maintenant` et se range en fin : elle ne décale rien. Une
  **suppression** en amont décale la suite vers l'arrière et **saute** un
  élément — que l'incrémental par `-lastUpdate` ne rattrapera jamais, un
  élément sauté n'ayant aucune date nouvelle.
- **Réconcilier par CARDINALITÉ est aveugle à ce saut** (démontré, pas
  supposé) : 120 items, perpage 50, suppression de l'index 0 après la page 0 →
  la page 1 saute l'ancien indice 50, et l'on obtient **119 identifiants pour
  119 annoncés**. Égalité, verdict « complet », élément perdu en silence. Seule
  la **décroissance du `count`** au fil des pages le trahit — et le `count`
  arrive dans *chaque* réponse de page, donc ce contrôle ne coûte rien.
- **Sous pagination par OFFSET, `lignes` suit la taille de la collection**,
  donc `lignes !== ids.size` implique `ids.size !== countFinal` : la troisième
  clause de cohérence ne peut **jamais** se déclencher seule. Elle est gardée
  comme **fil-piège** — si elle tire un jour, c'est que le modèle de pagination
  a changé sous nos pieds.
- **Une restauration depuis la corbeille décale vers l'AVANT** : elle réinsère
  un signet avec son `created` **d'origine**, qui peut tomber n'importe où dans
  l'ordre, et la page suivante **relit** un élément déjà lu. C'est un scénario
  réel de cette application, qui restaure elle-même.
- **`/collections` ne rend que les RACINES.** L'arborescence complète exige
  aussi `/collections/childrens` (§5.1 compte bien deux requêtes) ; s'en tenir
  à la première perd en silence l'essentiel de la hiérarchie.
- **Copies permanentes** : `GET /raindrop/{id}/cache` répond **303** (la doc
  annonce 307) vers une URL S3 signée ; la signature ne couvre que `GET`, donc
  un `HEAD` renvoie **403** — pas de sondage de taille. Suivre la redirection
  **à la main** (`redirect: "manual"`) : suivie automatiquement, l'en-tête
  `Authorization` est réémis vers une URL déjà signée (mesuré), que S3 rejette.
  **L'objet est stocké gzippé ET annoncé `Content-Encoding: gzip`** (mesuré le
  2026-09-18 : `206`, `Content-Range: bytes 0-0/3143395`) — donc `fetch`
  (undici) le **déplie tout seul** : « écrire tel quel » produit du HTML en
  clair sous un nom `.html.gz` que `gunzip` refuse, à 5,6 Mo là où l'objet
  stocké en fait 3,1. `archives.ts` recomprime quand la magie `1f 8b` manque.
  **Ce piège a survécu à son test** parce que le faux serveur servait les
  octets gzippés sans l'en-tête d'encodage : un faux infidèle sur un en-tête
  rend le test aveugle au seul comportement qu'il prétend couvrir.
- **`cache.size` est la taille STOCKÉE, pas décompressée** (mesuré le
  2026-09-19 : rapport 1,00 avec le `Content-Range` de S3 ; décompression
  réelle d'une copie **1,5×** ; une copie de 4 Ko stockée en clair, sans
  `Content-Encoding`). La distribution mesurée le 2026-09-18 (moyenne
  3,18 Mo, max 160,67) est donc des octets stockés — le budget d'archives,
  qui gère le disque, reste calibré juste ; toute lecture qui décompresse
  doit compter un multiple.

## Traps sélection du dossier — lot 2026-09-18

- **`/user` ne porte AUCUN compte de signets** (vérifié en réel le
  2026-09-18 : ni `bookmarks_count` ni équivalent dans la réponse). Le
  `?? 0` qui tenait cette place fabriquait un zéro **silencieux**, affiché
  tel quel par le premier lancement (« — 0 signets ») et par le panneau de
  sauvegarde. Le compte se dérive d'une lecture d'un item de la collection 0,
  dont la réponse porte le total ; `bookmarksCount` est **optionnel** et
  ABSENT quand la dérivation échoue — un zéro inventé se lit comme un fait,
  l'absence se rattrape à l'écran. Et, une fois de plus, **le faux serveur
  était infidèle** : il rendait un `bookmarksCount` en camelCase que la route
  ne lisait même pas.

## Traps filtre multi-étiquettes — lot 2026-09-19

- **L'opérateur `#` ne se comporte PAS comme `domain:`** (mesuré en réel le
  2026-09-19, lecture seule, 12 210 signets) : il est **insensible à la
  casse** (`#WEBDESIGN` → 1713 comme `#webdesign`) et les **guillemets sont
  transparents** (`#"webdesign"` → 1713, `#"webdesign" #"code"` → 113). On
  peut donc quoter systématiquement, ce qui protège l'étiquette qui porterait
  un espace — aucune n'en porte aujourd'hui, un renommage en fabrique une.
  Ce qui reste impitoyable : **pas de préfixe** (`#webdes` → 0) et **`tag:`
  n'existe pas** (→ 0).
- **Il n'y a PAS d'union.** `#webdesign OR #code` → **60**, soit moins que
  chacun : « OR » est lu comme un mot du texte libre et s'intersecte avec le
  reste. L'intersection (`#a #b` → 113 pour 1713 ∩ 886) est la seule
  sémantique offerte — ne pas dessiner d'interrupteur ET/OU, il n'y a rien
  derrière.

## Traps reprise en vol — lot 2026-09-19

- **Une pause de reprise DANS le créneau de file gèle l'interface.** La file
  est séquentielle : attendre 4 s sans rendre le créneau bloque le rang
  « interactif » derrière soi, tout ce que les deux rangs existent pour
  empêcher. Le retry s'enroule donc **autour** de `file.run`, une tentative =
  un créneau. Testable sans mesurer un temps : une file espionne qui
  journalise entrée/sortie doit rendre `entrée, sortie, pause, entrée, sortie`.
- **Un décorateur par job, pas une option de `makeLecture`.** L'instance de
  lecture naît au démarrage du sidecar, bien avant tout job ; or la reprise
  doit être interruptible par l'annulation de CE job. Poser le crochet à la
  construction imposerait un état mutable partagé entre jobs.
- **Une pause indivisible est une latence d'annulation.** 16 s d'attente
  d'un bloc, c'est 16 s sans réponse après un clic sur « annuler ». Dormir par
  tranches de 250 ms, en relisant `annule()` entre chacune.
- **Ne jamais retenter un 401/403/404.** Trois rejeux espacés transforment une
  erreur claire — jeton révoqué, collection disparue — en panne lente et
  inexplicable. Se retentent : 429, 5xx, et tout ce qui n'est pas un statut
  HTTP (coupure, `AbortError` du timeout, corps tronqué).
- **L'annulation peut arriver AILLEURS que dans la boucle qu'on a protégée.**
  Trouvé en écrivant le test, pas en relisant le code : le 429 tombait sur
  `releverWatermark`, qui PRÉCÈDE le balayage — hors du `catch` de `passer()`.
  Une erreur postérieure à une annulation doit se relire comme une annulation
  **à chaque niveau** où elle peut naître, sinon celui qui annule lit
  « http 429 ».

## Traps collections vides — lot 2026-09-20

- **`Promise.allSettled` lance TOUT EN PARALLÈLE — l'ordre du tableau n'y est
  qu'une intention.** Les ids triés feuilles d'abord partaient tous en vol au
  même tick ; seul le destinataire (la file à 550 ms, l'API Raindrop) voit un
  ordre, et l'arrivée de fetch concurrents ne le garantit pas. Dès qu'un
  ordre compte chez l'autre bout : boucle `for` + `await`. Le test qui le
  prouve RETIENT LA PREMIÈRE réponse (promesse libérée à la main) et asserte
  que le second appel n'existe pas encore — avec des mocks à résolution
  immédiate, allSettled passe pour séquentiel.

## Traps UX/UI — audit du 2026-09-23

- **Une route d'écriture ne croit pas l'état que le front lui décrit.**
  `DELETE /api/raindrops/:id?from=201` supprimait sans relire : la fiche
  périmée (sa requête n'était pas invalidée) ou un double clic renvoyaient
  la suppression sur un signet DÉJÀ corbeillé — définitive chez Raindrop.
  La route relit (`get_raindrop`) et refuse le -99 ; lecture impossible →
  refus. Coût : une requête de file (550 ms) par suppression unitaire.
