# Pièges — tests, typecheck et outillage

Déplacé d'`AGENTS.md` le 2026-11-14, texte inchangé. Chaque titre de
section reprend celui du lot d'origine (les commentaires du code et des
plans citent « CLAUDE.md §Traps … ») ; l'index de tous les lots est dans
`docs/agents/README.md`.

Vitest, jsdom, Testing Library, mocks, typecheck, cliquet de `scripts/build_app.py`, tests sensibles à la charge, sondes de mise en page, et les deux règles de test sorties des lots du 2026-09-18. À lire avant d'écrire ou de déplacer un test, ou quand une suite rougit sans raison apparente.

## Traps — pièges déjà établis

- **Imports relatifs avec extension `.js`** (moduleResolution nodenext) —
  sinon le build `tsc` est cassé au runtime.

## Traps sauvegarde — lot 2026-09-18

- **`vi.spyOn` sur un export de `node:fs/promises` est impossible en ESM**
  (« Module namespace is not configurable ») — passer par `vi.mock` avec
  passthrough intégral, et vérifier la portée (`pool: "forks"` sans
  `isolate: false` = isolation par fichier).
- **`repertoireTemporaire` rend une `string`, pas une fabrique.** Le patron du
  dépôt est `const dir = () => repertoireTemporaire("prefixe-")`
  (`sidecar/lockfile.test.ts`, `logger.test.ts`) — un répertoire neuf par
  appel, qui isole les tests.
- ~~**`npm run typecheck` est AVEUGLE sur les tests et sur `sidecar/testing/`**~~
  **GUERI le 2026-09-19** : `tsconfig.check.json` reprend le même périmètre
  sans les exclusions, et `npm run typecheck` chaîne les deux configs. La
  cécité venait de là : `tsconfig.json` sert AUSSI de config de build (il
  émettrait les tests dans `dist-sidecar`). Les **30 erreurs** qu'elle cachait
  étaient toutes réelles — 4 imports de `SidecarDeps` depuis `app.js` (qui ne
  l'exporte pas, tuant l'inférence de tous les params voisins), 3 chemins
  `shared/types` à un cran de trop, 3 helpers `req` annotés `Promise<Response>`
  sans être async, ~10 params implicitement `any`, des fixtures incomplètes, et
  **un type de production qui contredisait le runtime** : `acquireLock` refusait
  `pid` dans sa signature alors qu'il transmet l'objet tel quel et que le test
  du sidecar mort en dépend. Côté FRONT, rien ne change : `tsconfig.front.json`
  couvre déjà ses tests, et un `tsc` ad hoc y produit des faux positifs.

### La règle sortie de ce lot, sur les tests

> **Une assertion d'absence ne vaut que si l'on a montré que l'objet devait
> être là.**

Un test qui prouve qu'une archive a survécu doit d'abord prouver que son
identifiant était **hors** du jeu collecté — sinon il célèbre la survie d'un
objet que rien ne menaçait. Ce lot a produit une dizaine de tests creux, dont
trois attrapés uniquement par **sabotage** : réintroduire le défaut, vérifier
que le test échoue, revenir en arrière. Un test non sabordé n'est pas une
couverture, c'est une intention.

## Traps sélection du dossier — lot 2026-09-18

- **`tsconfig.front.json` inclut `src` en ENTIER, tests compris** :
  `npm run typecheck:front` les couvre. La cécité signalée plus haut ne vaut
  que pour le tsconfig **sidecar**, qui exclut `**/*.test.ts`. Corollaire : un
  `npx tsc` ad hoc sur un test front, privé des `types` du projet
  (`@testing-library/jest-dom`), produit des **faux positifs** — ne pas le
  faire, lancer le script.
- ~~**Le dépôt n'a pas d'ESLint** : les imports morts ne sont signalés par rien.~~
  **GUÉRI le 2026-09-23** : la passe manuelle laissait dériver (4 morts le
  2026-09-20, 5 de plus côté sidecar le 2026-09-23). `noUnusedLocals` vit
  désormais dans `tsconfig.front.json` et `tsconfig.check.json` — donc dans
  `npm run typecheck`/`typecheck:front` et `build:app` — mais PAS dans
  `tsconfig.json` (config de build du sidecar). ⚠️ Un nom préfixé `_` en est
  exempté : ne pas s'en servir pour saboter un test du drapeau.
- **Des tests SENSIBLES À LA CHARGE, pas instables — et ce n'est pas un jeu
  fixe.** Première occurrence : `linkchecker.test.ts` (« 200 → ok », « 301 →
  redirect ») et `lifecycle.test.ts` (« redémarre après un crash »,
  « restart() répare »), pendant qu'un `cargo test` tournait — la suite passe
  de 20 s à 191 s et les délais de 15-20 s expirent. Deuxième occurrence,
  **deux tests tout autres** (`CleanupDashboard`, `CollectionView`), cette
  fois sous un **scan antivirus à 51 % de CPU** (`com.avira.scanser`, plus
  CleanMyMac) : le montage d'environnement passe de 25 s à 614 s. Conclusion :
  **n'importe quel test à délai** tombe quand la machine sature. Avant de
  soupçonner le code, regarder `ps aux | sort -k3 -rn | head`. Seule et au
  calme, la suite rend 674/0. Ne pas lancer `npm test` et `cargo test`
  concurremment, et **ne pas contourner la garde** avec `--skip-tests` pour
  publier : le script annonce lui-même « ce build n'est pas livrable ».

## Traps interface — lot 2026-09-18 (soir)

- **Une route absente du mock ne ressemble pas à un mock absent.** `App.test`
  ne servait pas `/api/raindrops/:id` : `DetailPane` recevait la réponse de
  *health*, jetait sur `r.highlights.length`, et l'arbre se démontait — le
  panneau manquant passait pour un défaut du composant. J'ai perdu plusieurs
  essais à corriger du code sain. **Sonder avant de corriger.**
- **Un test de composant doit poser les MÊMES providers que `main.tsx`**
  (`AppStateProvider` ET `DragProvider`). Sans le premier, `useAppState` rend
  le contexte par défaut, dont `selectRaindrop` est un **no-op** : le clic ne
  fait rien, et le test accuse le composant.

### La règle sortie de ce lot, sur les bascules

> **Pour un contrôle qui bascule, l'aller ne prouve rien sans le retour.**

Mon test du repli de la barre latérale vérifiait que le bouton basculait son
`aria-pressed`. Il passait au vert sur un panneau **qu'on ne pouvait plus
rouvrir**. Tester l'état, c'est tester la moitié du contrat ; un interrupteur
se teste dans les deux sens, et l'on vérifie que la chose commandée a
réellement disparu — pas seulement que le bouton a changé d'avis.

## Traps filtre multi-étiquettes — lot 2026-09-19

- ~~**Le cliquet de `scripts/build_app.py` EXCLUT les tests**~~ — il les
  COMPTE depuis son ré-armement (« tests compris », comme AGENTS.md ; seuls
  les harnais `src/test/` et `sidecar/testing/` restent hors compte).
  `sidecar/api/routes/raindrops.test.ts` vivait à 430 lignes sans que rien
  ne le signale ; il fut découpé. **Et le gate a été ROUGE sans que personne
  ne le voie** (audit du 2026-09-23) : à `6f155db`,
  `ResultatsLiens.test.tsx` faisait 417 lignes — `build:app` s'arrêtait au
  cliquet, avant même les tests. Un lot commité sans `build:app` n'a pas
  passé le gate ; `npm test` vert ne le remplace pas.

## Traps garde de sélection — lot 2026-09-20

- **Migrer des tests entre fichiers par découpage de chaînes python :
  vérifier les positions relatives des bornes AVANT d'écrire.** Un
  `s.index(A)`/`s.index(B)` où B précède A découpe à l'envers et duplique
  des blocs — le fichier corrompu passait encore ses tests (doublons),
  seul `wc -l` a trahi. Reconstituer au `Write` intégral plutôt que
  rafistoler. L'autre extrémité du même piège (deuxième occurrence le
  2026-09-20) : la migration **ampute** la fermeture du `describe`, le
  fichier ne compile plus — mais dans un run multi-fichiers, le «
  Unexpected end of file » d'esbuild ne nomme pas le fautif. Passer esbuild
  sur CHAQUE fichier migré avant la suite, et `--noUnusedLocals` après (les
  helpers morts de l'origine ne sont signalés par rien).

## Traps reprise en vol — lot 2026-09-19

- **`npm test 2>&1 | tail -4 && git commit` COMMITTE SUR UN ÉCHEC** : le code
  de sortie d'un pipeline est celui de `tail`, pas de `npm test`. Pour toute
  exécution qui décide d'un commit : `npm test > log 2>&1; rc=$?`, puis tester
  `$rc`.

## Traps Nettoyage — lot 2026-09-19

- **Une route absente du mock rend `{}`, et `{}.find` jette.** Le mock de
  `CleanupDashboard.test` ne servait pas `/api/jobs` : l'arbre entier se
  démontait et le compteur manquant passait pour un défaut du composant.
  Deuxième occurrence de ce piège, après `/api/raindrops/:id` dans `App.test`.

## Traps signalétique et clavier — lot 2026-09-19

- **Une case « à faire » de la ROADMAP peut mentir depuis des jours, même
  écrite par soi.** Sur les sept points du lot a11y, **cinq étaient déjà
  faits** — vérifiés un par un avant d'écrire quoi que ce soit. La consigne
  existante (« vérifier `git log` avant de croire une case à faire ») vaut
  aussi pour ses propres notes ; ce qui restait n'était même pas en tête de
  liste.
- **`Record<string, unknown>` sur les props d'un composant rend `any` chaque
  paramètre de gestionnaire** — un `onChange(e)` sans type, dans un fichier
  que le typecheck couvre pourtant. Typer sur la balise
  (`ComponentPropsWithoutRef<T>`) rend le contrôle au compilateur.
- **Une comparaison `>=` contre `Date.now()` fait un test dépendant de
  l'horloge.** `avancementLiens(0)` compare à l'instant même : un résultat
  écrit dans la même milliseconde tombe pile sur la coupure et passe pour
  frais. Le test a fini par le démontrer en échouant. Ne PAS corriger la
  comparaison — `staleUrls` emploie la même, et les faire diverger ferait
  compter « frais » ici ce que le scan irait refaire là. C'est le TEST qui
  doit vieillir sa donnée plutôt que raboter le seuil.

## Traps collections vides — lot 2026-09-20

- **Changer une définition partagée invalide les tests qui la verrouillent
  AILLEURS que là où elle vit.** Le nouveau prédicat récursif de
  `collectionsVides` rendait faux un test de `CleanupView` qui exigeait
  « parent avec enfants ≠ vide » : le fichier qui VERROUILLE n'est pas le
  fichier qui DÉFINIT — grep les consommateurs avant de croire la suite verte.
- **`vi.fn(async () => ({}))` type chaque appel en tuple VIDE** —
  `mock.calls[i][1]` ne compile pas (TS2493). Nommer les arguments du mock
  (`async (_methode: string, _chemin: string, _corps?: unknown) => …`) une
  fois pour toutes.

## Traps UX/UI — audit du 2026-09-23

- **jsdom ne rend pas de mise en page, mais Chromium headless mesure** :
  `headless_shell --dump-dom` sur une page minimale qui charge le CSS
  compilé (`vite build --outDir <scratch>`) et écrit `getComputedStyle` dans
  le DOM. Ni l'app lancée, ni capture — une sonde de cascade.
- **`mockRejectedValue` (permanent) sur un `mutate()` sans `onError` a fait
  échouer un test par rejet non géré** alors que toutes ses assertions
  passaient ; `mockRejectedValueOnce` règle le cas. Cause exacte non
  élucidée — à garder en tête avant de soupçonner le composant.
- **`toHaveTextContent` normalise les espaces — y compris l'espace fine
  insécable (U+202F) de `toLocaleString("fr-FR")`** — mais pas la chaîne
  attendue : comparer un nombre formaté par expression régulière (`/1\s200/`).
- **`fireEvent.click` ne déplace pas le focus** : un test de restauration de
  focus passe sans le code qu'il prétend couvrir. Poser le focus à la main
  sur le bouton cliqué, comme le ferait l'utilisateur.

## Traps ergonomie — lot 2026-09-24

- **user-event v14 : chaque appel DIRECT (`userEvent.click`,
  `userEvent.keyboard`) ouvre une session neuve** — une touche Maj enfoncée
  par `userEvent.keyboard("{Shift>}")` ne survit pas au `userEvent.click`
  suivant, et un test de Maj-clic échoue sur du code juste. Une seule
  instance : `const user = userEvent.setup()`.
- **Des préférences en localStorage fuient d'un test à l'autre** (jsdom le
  garde dans le fichier) : `src/test/setup.ts` le vide après chaque test.
- **jsdom n'a pas de `PointerEvent`** : `fireEvent.pointerDown(el,
  {clientX})` perd `clientX` (repli sur un `Event` nu). Dispatcher un
  `new MouseEvent("pointerdown", {bubbles, clientX, button})`, comme les
  tests du glisser-déposer.
- **Sonde de mise en page : un enfant de hauteur fixe dans une colonne
  flex défilante RÉTRÉCIT** (`flex-shrink: 1`) — `scrollHeight ===
  clientHeight`, et la sonde conclut « ne défile pas » sur une mise en page
  juste. `flex-shrink: 0` sur le contenu de sonde (mesuré le 2026-09-24).
- **Un état de module en attente (`lib/demandeEdition.ts`) fuit d'un test
  à l'autre s'il n'est pas consommé** — vu sous sabotage : le témoin du
  test suivant tombait. Tout test qui en pose une la consomme.
- **Route absente du mock, troisième occurrence** : `api.get` mocké d'une
  seule réponse servait `/api/jobs` avec la forme des archives — `useOuvrirSignet`
  jetait sur `.some`. Un mock d'`api.get` répond PAR CHEMIN.
