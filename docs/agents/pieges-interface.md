# Pièges — interface (React, CSS, textes)

Déplacé d'`AGENTS.md` le 2026-11-14, texte inchangé. Chaque titre de
section reprend celui du lot d'origine (les commentaires du code et des
plans citent « CLAUDE.md §Traps … ») ; l'index de tous les lots est dans
`docs/agents/README.md`.

Webview React/Tailwind 4 : mise en page, boutons, glisser-déposer, accord en nombre, filtres, gardes de sélection, avis et Annuler, clavier. À lire avant de toucher à `src/` (composants, hooks, styles, `src/i18n/`).

## Traps — pièges déjà établis

- **Le preflight Tailwind rend un `<button>` SANS classe en TEXTE** : fond
  transparent, bordure 0, `cursor: default`. « Remplacer », « Restaurer » et
  « Supprimer la collection » vivaient ainsi invisibles (constaté en réel le
  2026-09-22). Tout bouton d'action porte la surface `btn` (ou `btn-icone`) ;
  et un bouton ne vit jamais en fin de ligne flex derrière des `shrink-0` —
  l'`overflow-hidden` de la ligne le rogne dès que le contenu est long. Il vit
  HORS de la colonne tronquée.

## Traps sélection du dossier — lot 2026-09-18

- **Sur `done`, le SSE sérialise le RÉSULTAT, pas l'événement**
  (`sidecar/api/sse.ts` : `"result" in evt ? evt.result : evt`). Côté front,
  `jobEvents` étale ce qui arrive : les champs du résultat sont donc **à plat**
  sur l'événement, `kind` mis à part. En revanche la **progression vit sous
  `progress`** — les deux formes diffèrent, et lire `evt.done` ne marche dans
  aucun des deux cas.
- **Chiffres en dur dans l'interface : jamais.** « 2 min 20, 245 requêtes »
  était la mesure faite sur UNE bibliothèque ; l'écrire dans un libellé la
  rendait fausse pour toute autre, et pour celle-là dès qu'elle change de
  taille. Ce qui nous appartient — 50 items par page, file à 550 ms — est une
  constante ; le reste se CALCULE sur `bookmarksCount` (`coutBalayage`).

## Traps interface — lot 2026-09-18 (soir)

- **Un en-tête pleine largeur ne se place PAS dans la grille.** L'en-tête de
  l'app était la cellule ligne 1 / colonne 1 — donc de la largeur de la barre
  latérale. Replier cette colonne à 0 repliait l'en-tête avec elle : le bouton
  de repli disparaissait (plus aucun moyen de rouvrir) et les icônes de
  réglages et de thème se déplaçaient. Ce qui appartient à l'APPLICATION vit
  **hors** de la grille ; la cellule laissée vacante devient un `<div>` vide,
  pour que `TopBar` reste en colonne 2.
- **Un panneau replié se DÉMONTE, il ne se réduit pas à zéro.** Une colonne de
  0 px laisse son contenu atteignable au clavier : des arrêts de tabulation
  dans un panneau qu'on ne voit pas. `{repliee ? <div aria-hidden /> : <Sidebar />}`.
- **`FantomeDrag` ne pose `user-select: none` qu'une fois le fantôme APPARU**,
  donc après le seuil de 5 px : les cinq premiers pixels d'un glissement
  démarraient une sélection de texte, ce qui faisait échouer le geste — y
  compris le déplacement d'une sélection multiple, qui fonctionnait pourtant.
  La ligne porte `select-none` ; le texte se copie depuis le détail.
  **Encore insuffisant (2026-09-20)** : avec la ligne protégée, WebKit
  amorce quand même la sélection sur les ZONES TRAVERSÉES (barre latérale,
  fiche) — l'ancre `none` ne bloque pas l'amorce ailleurs, et la garde du
  fantôme arrive quelques frames React trop tard. La garde vit désormais
  AU POINTERDOWN du geste (`useDragBookmark`), restaurée au relâchement, au
  pointercancel, et au démontage — ce dernier dans un `useEffect` à deps
  vides SÉPARÉ : un re-render qui re-court l'effet des listeners ne doit
  jamais tuer un geste en cours (le geste vit hors du rendu, par design).
  **Encore insuffisant (2026-09-22, mesuré par sonde dans le vrai
  webview)** : `element.style.userSelect = "none"` (forme STANDARD, inline)
  y est POSÉ mais IGNORÉ — le computed reste `text` ; WebKit n'obéit qu'à
  la forme PRÉFIXÉE, que l'inline standard ne porte pas (le `select-none`
  de Tailwind marchait parce que le CSS compilé émet LES DEUX formes). La
  garde est donc une FEUILLE DE STYLE dynamique (`style[data-garde-drag]`,
  `body, body *` + les deux formes + `!important`), posée au pointerdown,
  retirée à la fin — et testable en jsdom par l'existence de l'élément
  (`style.setProperty("-webkit-…")` y est avalé : n'assertionner jamais le
  préfixé via l'API inline).
- **Accord en nombre : la règle est FRANÇAISE.** `t()` choisit entre deux
  formes séparées par `|` sur la variable `n` — **le singulier vaut pour 0
  comme pour 1**, le pluriel à partir de 2. Sans ce mécanisme on écrivait
  « 1 instantanés conservés ». Une chaîne à deux comptes variables ne
  s'accorde pas ainsi : elle passe `n` pour celui qui porte l'accord et garde
  la forme `(s)` pour l'autre. Aucune valeur ne doit porter plus d'un `|` —
  un test du dictionnaire le refuse.
- **La sentinelle du défilement infini se réarme à chaque rendu.** Son
  observeur est recréé par le callback ref à chaque rendu — or
  `fetchNextPage()` en provoque un, et la sentinelle est TOUJOURS dans le
  champ : sans garde sur `isFetchingNextPage`, elle rappelle aussitôt.
  **Mesuré dans la fenêtre Tauri : cinq requêtes pour la même page sur un
  seul défilement.** Ce n'est pas qu'un gaspillage — la file du sidecar est
  séquentielle et espacée de 550 ms, donc ces doublons prennent la place des
  autres appels : une fiche reste en « Chargement… » pendant que la liste se
  rattrape.

## Traps filtre multi-étiquettes — lot 2026-09-19

- **`Object.fromEntries(new URL(req.url).searchParams)` ne garde que la
  DERNIÈRE valeur d'une clé répétée.** `?tags=a&tags=b` s'y réduit à `b`,
  sans erreur : un filtre sur deux étiquettes qui n'en applique qu'une, et une
  liste trop large que rien n'explique. Les valeurs répétées se relisent par
  `getAll` APRÈS l'aplatissement. **Un test à UNE étiquette passe au vert sur
  cette route cassée** — le piège ne s'attrape qu'à deux.
- **`String(["a","b"])` rend `"a,b"`.** Un `qs()` qui fait `p.set(k, String(v))`
  sérialise donc un tableau en une valeur unique, silencieusement. Répéter le
  paramètre (`p.append`), jamais joindre : un séparateur suppose une étiquette
  qui ne le contient pas, et rien ne le garantit.
- **Une liste VIDE ne hache pas comme `undefined`.** La clé de cache de
  `useRaindrops` est l'objet de requête entier : `{tags: []}` et `{}` sont
  deux entrées distinctes, donc retirer la dernière étiquette rouvrirait une
  seconde entrée pour la liste non filtrée déjà chargée. `listQueryArgs`
  ramène le vide à `undefined`, que `JSON.stringify` efface. Même raison pour
  **trier** la liste : `["a","b"]` et `["b","a"]` sont le même filtre et
  doivent produire la même clé.
- **Un filtre à bascule doit se voir là où on le clique.** Une pilule déjà
  retenue, rendue comme les autres, invite à refaire ce qui est fait — et son
  clic surprend en défaisant. `aria-pressed` + inversion des teintes (la
  TEINTE ne bouge pas : c'est le rôle qui change, pas l'identité).

## Traps garde de sélection — lot 2026-09-20

- **Un `disabled` n'est pas une garde structurelle.** La garde « un groupe
  garde toujours un représentant » vivait dans un `verrouille` calculé par
  `items.length - cochees.size === 1` — or `cochees` (state local) survit aux
  données : un refetch de scan (l'invalidation `["analysis"]` passe outre
  `staleTime: Infinity`, et la promesse d'`useStartScan` survit au démontage
  du composant qui l'a lancé) change les items d'un groupe à clé inchangée
  PENDANT que la vue est montée. Cochés fantômes → le verrou s'ouvre ;
  gardé disparu → `find(...)!` rend `undefined` et le `!` crashe le rendu.
  **Lire toujours l'intersection cochés ∩ vivant** (`cocheesDe`), et jamais
  de `!` sur un `find` de rendu.
- **Cette app n'a PAS d'ErrorBoundary** : un TypeError au rendu est un
  écran blanc, pas un panneau. Tout garde « ça ne peut pas arriver » doit
  alors se payer un `if (!x) return` — la branche impossible est celle qui
  arrive au refetch suivant.
- **Un keydown « englobant » doit se taire quand le geste naît dans un
  contrôle interne.** `LigneActivable.Ligne` « entrait » à chaque Enter —
  y compris quand la ligne était déjà active et le focus sur son bouton :
  le focus sautait au premier contrôle et le click d'Entrée partait de la
  CASE au lieu du bouton visé. Règle : `if (e.target !== e.currentTarget)
  return` — trouvé en écrivant le test (deux items pour que l'assert final
  distingue), pas en relisant le code.

## Traps signalétique et clavier — lot 2026-09-19

- **L'absence d'une marque n'est pas une information neutre.** Dès que
  certaines lignes portent un filet, les autres se lisent comme vérifiées :
  l'inférence naît de la PRÉSENCE des marques, pas d'un texte. Or « pas de
  marque » recouvre vérifié sain, jamais vérifié, et périmé au sens du TTL.
  La limite est tablée dans DESIGN.md §5 plutôt que laissée tacite.

## Traps lecture et fenêtre — lot 2026-09-21

- **Hisser PUIS redescendre fait sortir chaque image une fois par ancêtre.**
  `extraireBlocs` hissait les images d'un conteneur (`querySelectorAll`)
  avant d'y descendre : une image à deux niveaux de `<div>` sortait trois
  fois (« en plusieurs exemplaires » rapporté en réel). Le test existant
  verrouillait le cas sans conteneur — aveugle, encore lui. Mono-passe à la
  Karakeep (`parseHtmlSubprocess.ts` : Readability traite le document sur
  place, une image ne peut sortir qu'une fois) ; les images internes à un
  bloc sortent avant le texte de CE bloc. À considérer si des images
  « cassées » apparaissent : Karakeep normalise AUSSI le lazy-load
  (`data-src`/`data-actualsrc`… → `src`, seulement si `src` absent ou
  placeholder data-URI ≤ 200 caractères) — jamais observé sur nos archives,
  pas implémenté sans preuve.

## Traps UX/UI — audit du 2026-09-23

- **Une règle HORS `@layer` écrase tout utilitaire Tailwind v4** (les
  utilitaires vivent dans `@layer utilities` ; une règle hors couche gagne
  sur toute règle en couche, quelle que soit la spécificité). `.btn` et
  `.input` étaient hors couche : « Exécuter » de la Revue rendait **28 px sur
  fond transparent** (mesuré dans Chromium sur le CSS compilé ; DESIGN §8 :
  38 px sur `sel`), le rouge `border-app-broken text-app-broken` et la
  bordure rouge du champ SUPPRIMER disparaissaient. Les tests passaient :
  `toHaveClass` prouve la classe, pas son effet. Toute primitive destinée à
  être ajustée vit dans `@layer components` (`src/styles.test.ts` le garde).
- **Le preflight v4 pose `opacity: 1` sur tout bouton désactivé.** Sans
  `.btn:disabled`, un bouton inerte ressemble trait pour trait à un actif,
  curseur-main compris.
- **Un message posé juste avant un démontage n'existe pas.** BulkBar posait
  « N sans origine connue » PUIS vidait la sélection, qui démonte la barre :
  le message n'a jamais pu s'afficher. Chercher le `return null` en amont de
  tout état « à afficher ensuite ».

## Traps ergonomie — lot 2026-09-24

- **Un avis rendu seulement dans la branche « liste pleine » disparaît
  quand l'action vide la liste** — tout déplacer hors d'une collection
  emportait l'Annuler. Tout retour d'action se rend dans les DEUX branches
  (`AvisDepot`).
- **« Annuler » n'est offert que s'il ne défait QUE ce qu'on a fait** :
  restaurer après une mise à la corbeille où certains y étaient déjà les
  sortirait aussi ; retirer une étiquette posée par le geste l'ôterait à
  ceux qui la portaient avant. Dans le doute, l'avis sans Annuler.
- **La barre de sélection et le dépôt partagent leurs verbes** : `agir`
  (useDragBookmark) joue la table des sortes sans le geste, et sa promesse
  dit si l'action a abouti — la barre ne vide la sélection qu'à ce prix.
  Un nouveau verbe « exécuté sans Revue » passe par là, pas par une route
  à côté : l'avis, l'Annuler et l'erreur viennent avec (spec §4.3 amendée).
- **Une touche d'action sur une ligne ne vise que l'élément qui porte
  `data-signet`** (l'enveloppe de ligne, la tuile) — jamais `closest()` :
  un ⌫ né dans la case à cocher remonterait jusqu'à la ligne. Et en
  corbeille, ⌫ ne fait rien : y renvoyer un signet le détruit.
