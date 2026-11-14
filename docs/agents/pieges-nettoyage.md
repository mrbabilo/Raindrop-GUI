# Pièges — Nettoyage et analyses

Déplacé d'`AGENTS.md` le 2026-11-14, texte inchangé. Chaque titre de
section reprend celui du lot d'origine (les commentaires du code et des
plans citent « CLAUDE.md §Traps … ») ; l'index de tous les lots est dans
`docs/agents/README.md`.

Scan des liens, doublons, collections vides, compteurs, instantané partagé des analyses. À lire avant de toucher au Nettoyage (`sidecar/analysis/`, `sidecar/trash/`, vues du Nettoyage), avec `docs/DOMAINE.md`.

## Traps — pièges déjà établis

- **Un échec transport n'est pas un lien mort** : mort = 4xx/5xx, DNS
  inexistant, timeout, connexion refusée (DOMAINE.md). Tout autre échec réseau
  (reset, TLS, protocole — anti-bot, certificats, HTTP/2) part en
  `indeterminate`, au check (`verdictTransport`) ET à la lecture des caches
  anciens (`reclasseTransport`, précédent `filtrerGeneriques`). 367 verdicts
  réels changeaient de catégorie le jour du correctif — dont un site actif
  signalé à l'usage.

## Traps Nettoyage — lot 2026-09-19

- **Un résultat de scan indexé par URL n'est pas un résultat par SIGNET.**
  `allResults()` rendait `Object.values(results)`, donc une ligne par adresse ;
  430 signets de la bibliothèque réelle partagent une URL au caractère près,
  soit jusqu'à **242 signets morts invisibles**. Le `raindropId` stocké dans le
  résultat est celui du DERNIER vérifié — un hasard d'ordonnancement, pas une
  désignation : il se recalcule depuis l'index. Le stockage par URL reste
  juste (une URL ne se vérifie qu'une fois) ; c'est la LECTURE qui doit
  redistribuer.
- **Un index jamais élagué devient dangereux dès qu'il DÉCIDE.**
  `setItemsIndex` fusionnait : anodin tant qu'il ne servait qu'à décorer une
  ligne d'un titre, fatal depuis qu'il décide quelles lignes exister — un
  signet supprimé ressusciterait dans les liens morts, avec une action qui ne
  peut plus aboutir. Il REMPLACE désormais ; c'est sûr parce que l'appelant ne
  le nourrit que d'instantanés complets (le cas annulé est traité avant).
- **Le scan vérifiait la même URL une fois par signet.** `checkAll` ne
  dédoublonnait pas ses cibles : mesuré, **11 968 URL distinctes pour
  12 210 signets**, soit 242 requêtes de 10 s pour un verdict identique. Le
  test existant affirmait `27` avec le commentaire « 25 + 2 doublons
  fixture » — il **verrouillait le gaspillage**.
- **« 0 » sur un cache vierge est un mensonge d'écran, pas de sidecar.** La
  route rend honnêtement `total: 0` ; c'est l'interface qui l'affichait comme
  un résultat. Un compteur dont l'analyse dépend d'un scan jamais lancé doit
  dire « jamais analysé ». Même faute que le `bookmarksCount` à zéro.
- **Un composant qui possède l'état d'un job le perd au démontage.**
  `BlocScan` gardait `{jobId, controller}` en state local : quitter le
  Nettoyage pendant une analyse de 12 210 liens rendait le scan insuivable ET
  **inannulable**, alors que `GET /api/jobs` porte tout (mesuré : `300/12210`
  avec son libellé). Le patron d'adoption existait déjà pour la sauvegarde
  (`suiviSauvegarde.ts`) — il n'avait simplement pas été appliqué ici.
- **Un compteur de GROUPES ne se lit pas comme un compteur d'objets.**
  « Doublons 414 » se lisait « 414 signets en double » ; la mesure réelle donne
  **414 groupes pour 1 032 signets, dont 618 copies retirables**. Le nombre qui
  dit ce qu'on gagne à nettoyer n'apparaissait nulle part.
- **La reprise d'un scan de liens EXISTAIT sans se voir.** Les résultats sont
  persistés tous les 20 et `staleUrls` exclut ce qui est frais : relancer ne
  refait que le reste. Mais `lastScan` ne se pose qu'à l'achèvement, donc
  l'écran annonçait « jamais » au-dessus de milliers de liens vérifiés, puis
  une progression repartant de zéro sur un total mystérieusement réduit.
  `avancementLiens()` le lit dans le cache, sans une requête.

## Traps signalétique et clavier — lot 2026-09-19

- **La route `/etats` doit appeler `resultatsParSignet()`, jamais
  `allResults()`** : ce dernier rend une ligne par URL, et la liste ne
  marquerait qu'un seul de trois signets partageant une adresse morte — le
  défaut corrigé le matin même, rouvert ailleurs le soir.

## Traps collections vides — lot 2026-09-20

- **Une ligne de liste peut devenir un parent quand la définition s'élargit.**
  L'ancien prédicat ne listait que des feuilles, donc le DELETE individuel
  d'une ligne était sûr ; le nouveau liste des parents (d'enfants vides) et
  le DELETE d'une seule ligne laissait Raindrop emporter ou déraciner les
  enfants. La ligne emporte désormais la chaîne entière (`chaineDe` +
  `triPourSuppression`), et le compteur de la Revue dit la chaîne, pas la
  ligne.

## Traps optimisation — lot 2026-09-24

- **Mesurer un `save()` à la taille RÉELLE avant d'en fixer la cadence** :
  `npx tsx` sur un script `.mts` (le `.ts` sort en CJS et refuse le
  top-level await) qui remplit un `AnalysisCache` de 12 210 signets et
  résultats — 6 Mo, 55 ms de boucle d'événements bloquée par écriture. Le
  « tous les 20 » paraissait anodin ; il valait 611 écritures par scan.
- **L'instantané partagé des analyses ne vaut que tant que l'app n'écrit
  pas** : `surveillerEcritures` (analysis/ecritures.ts) enveloppe le MCP des
  routes et le REST direct dans index.ts ; un outil inconnu compte comme
  écriture. Toute NOUVELLE voie d'écriture chez Raindrop (hors deps.mcp /
  deps.direct) doit appeler `scanner.invaliderInstantane()` — sinon les
  analyses travaillent 10 minutes sur une bibliothèque qui n'existe plus.
