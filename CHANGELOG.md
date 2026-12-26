# Changelog

Format [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
versionnement [SemVer](https://semver.org/lang/fr/).

## [Unreleased]

### Sécurité

- **vite 7.3.6 → 7.3.8** (reste en 7, sans passer à vite 8) : corrige
  GHSA-p4f5-76q4-ffq7, critique, inscrite au catalogue KEV de la CISA —
  exécution de code à distance par un serveur de développement exposé au
  réseau — et GHSA-rq7h-c2jc-7f22 (fichiers hors `server.fs.allow`).
- **@modelcontextprotocol/sdk 1.30.0 → 1.32.3** (plancher `^1.32.3`) : corrige
  4 failles hautes et 2 moyennes (taille des requêtes, sessions des tâches,
  OAuth, jetons d'une autre audience). `@kud/mcp-raindrop-io` 1.3.1 partage
  la même copie.
- Repérées par Saarbar (SBOM local du 2026-12-26). `build:app` vert :
  1 283 tests, typecheck, cliquet.

### Ajouté

- La fiche d’un signet affiche maintenant sa nature avec son pictogramme et
  son libellé (lien, article, image, vidéo, document ou audio), ainsi que le
  pictogramme de diagnostic courant lorsqu’il est invalide, redirigé, à
  vérifier ou en doublon. Elle partage le cache d’analyse de la liste et ne
  déclenche aucune requête tant qu’aucun signet n’est sélectionné.

### Validation

- 1 283 tests Vitest et 92 tests navigateur réussis. L’affichage conjoint de
  la nature et du diagnostic dans la fiche est vérifié sur Chromium et WebKit,
  dans les profils clair et sombre compact.

## [0.1.0-pre.23] — 2026-10-15

[Release GitHub](https://github.com/mrbabilo/Raindrop-GUI/releases/tag/v0.1.0-pre.23)
— préversion macOS Apple Silicon (arm64).

### Ajouté

- Les liens invalides, redirections, résultats à vérifier et doublons ont
  chacun un pictogramme propre dans les compteurs du Nettoyage, les lignes de
  résultats et les vues liste/mosaïque. Chaque icône porte un nom accessible ;
  les cartes qui donnent déjà ce nom évitent de le faire annoncer deux fois.
- Maintenir le bouton principal sur une case puis survoler d’autres cases
  applique le même état à toute la traversée. Le geste fonctionne dans la
  bibliothèque, les collections, le Nettoyage, les doublons et la Revue ; un
  survol passif ne change rien, Maj-clic conserve la sélection de plage et la
  garde des doublons laisse toujours un exemplaire.

### Modifié

- La signalétique de diagnostic associe désormais le filet existant à une
  silhouette distincte : chaîne rompue, flèche de redirection, point
  d’interrogation ou copies superposées. Un résultat HTTP indéterminé conserve
  bien sa marque « à vérifier », même lorsqu’il expose une URL finale.
- Les cases réagissent au survol et à la pression en 120 ms. Les lignes de
  bibliothèque, Nettoyage et Revue partagent une réponse de surface discrète,
  sans animer la position des lignes virtualisées. La réduction des mouvements
  coupe toujours toutes les transitions.

### Validation

- 1 282 tests Vitest et 88 tests navigateur réussis. Le geste de peinture et
  les quatre diagnostics sont validés sur Chromium et WebKit, dans les thèmes
  clair et sombre compacts ; les tests couvrent aussi la désélection, le survol
  passif, Maj-clic, le clic simple et la garde du dernier doublon.

## [0.1.0-pre.22] — 2026-10-15

[Release GitHub](https://github.com/mrbabilo/Raindrop-GUI/releases/tag/v0.1.0-pre.22)
— commit `e5d1544`, préversion macOS Apple Silicon (arm64).

### Correction — ouverture d’un doublon périmé

- Un HTTP 404 confirmé à l’ouverture d’une fiche affiche « Ce signet n’est plus
  accessible dans votre compte Raindrop ». Le message ambigu du connecteur MCP
  est vérifié par une lecture REST ciblée ; une panne réseau/serveur n’est jamais
  assimilée à une disparition.
- Depuis les doublons, « Actualiser les doublons » relance l’analyse sur demande,
  avec attente et erreurs visibles. L’instantané périmé n’est pas réutilisé après
  le 404 confirmé. Aucun signet n’est supprimé automatiquement.

### Interface et mouvement — première passe pilote

- Bibliothèque : titre visible, filtre nommé, recherche adaptable ; navigation
  et fiche sur toute la hauteur, contrôles de 32 px et actions primaires contrastées.
- Nettoyage : cartes structurées, introduction et analyses distinctes des compteurs.
- Revue : fiche temporairement masquée, sélection retrouvée au retour et
  confirmation irréversible explicitée.
- Transitions de 120 ms, entrées de panneaux/dialogues de 180 ms et indicateur
  de chargement accessible ; réduction des animations respectée.
- Tests navigateur de mise en page, contraste, focus et mouvement ajoutés.
  Les écrans pilotes restent à examiner avant généralisation de la charte.

## [0.1.0-pre.21] — 2026-10-15

[Release GitHub](https://github.com/mrbabilo/Raindrop-GUI/releases/tag/v0.1.0-pre.21)
— commit `5cc3ca8`, préversion macOS Apple Silicon (arm64).

### Ajouté

- Harnais Playwright : 52 scénarios sur Chromium/WebKit, thèmes clair/sombre,
  formats 1280×800 et 960×600, captures et traces de diagnostic.
- Audit transversal, proposition de charte UI v2 et roadmap réconciliée avec
  les 61 commits GitHub intégrés depuis la base locale `6f155db`.
- Lots amont depuis pre.20 : historique et raccourcis de navigation, édition
  du classement, fiche redimensionnable, actions directes avec Annuler.

### Corrigé

- Le succès d’une création conserve le brouillon saisi pendant l’envoi.
- Toute l’exécution de Revue est protégée par un verrou synchrone, y compris
  les suppressions séquentielles de collections.
- Les réglages reçoivent et contiennent le focus, le rendent au déclencheur
  et interceptent Échap sans fermer la fiche ; ⌘R natif est bloqué en modale.
- La palette fait défiler son option active pendant la navigation clavier.
- Correctifs amont intégrés : persistance du cache d’analyse sérialisée,
  titre associé à son URL, fiche actualisée après restauration, erreurs
  explicites et découpage des tests au-delà du plafond de taille.
- Signature ad-hoc du bundle macOS explicitement configurée ; le build refuse
  une signature invalide ou une version de bundle incohérente.

### Publication et validation

- DMG, ZIP et fichier d’empreintes SHA-256 publiés et vérifiés.
- 1 263 tests Vitest, 52 tests navigateur et 73 tests Rust réussis ; deux tests
  Vitest et deux tests Rust ignorés. Typechecks et build natif complet réussis.
- Signature ad-hoc, sans Developer ID ni notarisation Apple. La charte v2
  reste une proposition ; les validations natives manuelles et les autres
  constats ouverts restent dans la [roadmap](docs/ROADMAP.md).

## Historique des lots précédents

L'application se construit depuis le dépôt (`npm run build:app`, archives
avec `npm run release`) et se lance en développement
(`./scripts/dev-sidecar.sh` puis `npm run dev`, ou `npm run tauri:dev`).
Les préversions sont publiées sur GitHub Releases avec une signature ad-hoc,
sans Developer ID ni notarisation Apple.

### Ajouté

#### La revérification des indéterminés (2026-09-22)

- **« Revérifier (n) » dans la vue « À vérifier à la main »** : re-regarder
  ce qu'on n'a pas su classer — 401/403/429 et verdicts transport — sans
  balayer la bibliothèque ni toucher au TTL du reste. Le scan TTL ne
  refera pas ces URLs derrière la revérification : elles redeviennent
  fraîches, lui épargnant autant de requêtes.
- **La revérification cible ce que l'écran montre**, pas le stockage brut :
  les caches anciens reclassés transport se font re-regarder aussi — la
  cohérence écran/action est verrouillée par un test.
- **Un job comme les autres** : progression et annulation dans la vue,
  adoption en vol par /api/jobs (quitter la vue pendant le job ne le rend
  ni insuivable ni inannulable). La garde est celle du domaine liens — pas
  de scan et de revérification en même temps, dans les deux sens. Et une
  revérification n'est pas un scan : « Dernier scan » ne bouge pas,
  sinon « Relancer » croirait tout fait.

#### Les vues sauvegardées — smart lists (2026-09-22)

- **« Sauvegarder la vue » dans la barre d'outils**, visible seulement
  quand un filtre est actif : champ inline prérempli (recherche ou première
  étiquette retenue), Enter pose, Échap annule.
- **La vue vit dans la barre latérale** (« Vues sauvegardées ») : le clic
  rejoue collection, filtres ET tri stockés — aucune logique propre, le
  parser des listes fait le reste. Renommage au survol, suppression sans
  frappe (une vue se recrée en trois clics).
- **La marque ne ment pas** : tout filtre posé sur la smart list ouverte
  éteint sa marque (la liste filtrée reste) ; supprimer la vue ouverte
  aussi. Un JSON local en dossier de données — absent ou corrompu, la
  section se masque, l'app ne casse pas.

#### L'inversion fiche ↔ lecture (2026-09-22)

- **Le clic principal de la bibliothèque (liste, mosaïque, vue collection)
  ouvre la lecture** du contenu archivé ; la fiche l'accompagne en colonne
  de droite. Non lisible → le clic ouvre la fiche, où la raison est nommée
  — jamais un écran d'échec. Les vues de Nettoyage gardent clic → fiche
  (garde de test).
- **La lecture perd son rail** : une ligne de tête porte provenance · date
  · temps. La barre (avec « Fermer ») vit hors du défilement, portée par
  une ombre légère, et une barre de position horizontale suit l'avancement
  de la lecture (présentative — la barre native dit déjà le reste).
- **La feuille de lecture** : titres serif à leur taille, respirations
  entre blocs, citations au filet, code en chasse fixe, liens hérités au
  soulignement discret — le preflight de Tailwind aplatissait tout en mur
  de texte. Tout en jetons, dark mode gratuit, aucune dépendance nouvelle.
- **« Lire » se masque** quand c'est déjà ce signet qu'on lit — un seul
  point d'entrée par geste.
- **`DetailPane` repasse sous la cible** (322 → 282 lignes) : le bloc
  corbeillé est extrait (`DetailPane.corbeille.tsx`), son test suit sans
  changer.

#### La lecture et la page web (2026-09-21)

- **« Lire » ouvre le contenu archivé dans l'app** : colonne serif à
  ~66 caractères, sans la mise en page de la page d'origine (dont les CSS
  manquent : la fidélité n'y rendrait qu'une page cassée). Titres,
  emphases, listes, citations, code et images survivent — whitelist
  stricte reconstruite en arbre, jamais d'`innerHTML`.
- **Le rail de droite porte les métadonnées** : titre, domaine,
  collection, étiquettes (en texte, pas des pilules cliquables), la
  **provenance** (« archive locale » ou « copie permanente »), la **date
  de l'archive** — lire sans montrer la fraîcheur de ce qu'on lit cacherait
  la moitié du diagnostic — et le temps de lecture calculé.
- **La copie permanente se télécharge à la volée** : un signet copiable
  mais pas encore archivé localement se télécharge puis s'ouvre ; l'échec
  est nommé inline, la vue ne bouge pas.
- **« Lire » nomme ce qui manque** quand il est désactivé : ni archive ni
  copie, copie en échec côté Raindrop (raison traduite), archivage déjà en
  cours. **Chaque échec de lecture a sa raison** — archive disparue entre
  la fiche et le clic, garde de 64 Mo dépassée, archive défectueuse,
  extraction vide — avec « Voir la page » en issue de secours, partout.
- **« Voir la page » ouvre l'URL dans une fenêtre de l'app**, distincte du
  navigateur système : http/https seulement, jamais `file://` ni
  `javascript:`, et **zéro capability** — le site ouvert ne peut rien
  invoquer de l'application. Rouvrir la même URL concentre la fenêtre
  existante au lieu d'en multiplier.
- La lecture est **pleine largeur** (la fiche cède la place, la sélection
  reste) ; « Fermer la lecture » revient à la vue d'origine.
- Sous le capot : la route sert le `.html.gz` **décompressé en flux** avec
  refus nommés à froid, la date d'archive transite par `X-Archive-Date`,
  et l'extraction vit côté webview (DOMParser, zéro dépendance).

#### Sortir de la corbeille, restaurer partout, le journal lisible (2026-09-20 → 2026-09-21)

- **« Restaurer » dans la fiche** d'un signet corbeillé : à l'origine
  mémorisée, ou vers une destination choisie dans la fiche si l'origine est
  inconnue (§4.2 — même mécanique que la vue corbeille du Nettoyage).
- **« Restaurer (n) » dans la barre de sélection** en vue corbeille :
  exécution directe (une restauration est réversible — pas une Revue) ;
  les sans-origine sont comptés inline, « Corbeille » se masque.
- **Le dépôt du glisser-déposer s'étend** : déposer sur la Corbeille met à
  la corbeille (origines lues par le sidecar), sur **Favoris** marque
  favori, sur **« Tous »** sort de la collection, sur **une étiquette** de
  la barre latérale marque avec elle (union, jamais remplacement). Chaque
  destination s'allume au survol.
- **Le journal lisible dans les Réglages (⌘,)** : écritures, jobs et
  erreurs du jour — « Rafraîchir » relit, « Copier » emporte le texte.
- **« Non classés » et « Non-taggés »** remplacent « Non-lus » (vide par
  nature dans cette bibliothèque) : une vraie collection, listable et
  destination de dépôt, et le filtre `notag`.

#### La nature identifiée, la grille qui garde sa place (2026-09-20 → 2026-09-21)

- Le glyphe de nature est accompagné de **son libellé en toutes lettres**
  (« Lien · exemple.com », « Vidéo · … ») en liste et en grille — une icône
  à deviner n'identifie pas (DESIGN §2.1 documente l'évolution). Un type
  inconnu de Raindrop se rend tel quel.
- **La vignette de mosaïque ouverte porte la surface `sel`** et est ramenée
  en vue quand le panneau détail fait re-flux la grille.
- **La version et le changelog dans l'app** : la version installée en pied de
  barre latérale ; dans les Réglages, la dernière publication (API GitHub
  publique du dépôt, `releases?per_page=5` car `latest` exclut les
  préreleases) et ses notes quand une mise à jour existe — comparaison
  numérique des préreleases (une comparaison lexicale dirait pre.9 >
  pre.10), échec GitHub silencieux.

#### Sidecar — plan 1/3, 16 tasks (2026-09-15 → 2026-09-16)

- Pont vers `@kud/mcp-raindrop-io` **épinglé à 1.3.1**, lancé en
  sous-processus : connexion typée, erreurs distinguées
  (`MCP_TIMEOUT` / `MCP_CRASHED` / `RAINDROP_API`), redémarrage
  automatique ×3 avec backoff.
- **API REST locale** (Hono) bindée sur `127.0.0.1` port 0, jeton Bearer,
  erreurs uniformes : raindrops, collections, tags, highlights, user,
  maintenance. Le token Raindrop ne traverse jamais HTTP.
- **File d'appels espacée de 550 ms** (≈ 109 req/min sous la limite de
  120) : le 429 étant indétectable à travers le MCP, la prévention est
  proactive. Retry sur les lectures seulement, jamais sur les écritures.
- **Moteur d'analyse local** : normalisation d'URL et doublons (exacts,
  normalisés, approchants) ; vérificateur de liens suivant les chaînes de
  redirection (concurrence 6, timeout, retry, annulation).
- **Jobs SSE** : progression, annulation, battement de cœur ; snapshot
  paginé 50/page et cache `analysis.json` écrit atomiquement, avec durée
  de vie.
- Démarrage : configuration par l'environnement, journaux JSONL gardés
  7 jours, fichier de verrou porteur du port (jamais du token).
- `POST /api/raindrops/unrestore` — restauration depuis la corbeille, avec
  mémoire de la collection d'origine (Raindrop ne la conserve pas).

#### Interface — plan 2/3 (2026-09-16 → 2026-09-17)

- Shell à **trois panneaux**, textes en français centralisés, thème clair
  et sombre.
- **Navigation** : vues fixes, collections arborescentes, étiquettes
  cliquables (filtre serveur `#tag`).
- **Liste** virtualisée à défilement infini, avec sélection multiple, et
  **mosaïque** en second mode. Recherche débouncée, tri, filtres domaine
  et dates, puces de **nature du contenu**.
- **Détail permanent** : aperçu, édition en ligne, favori, mise à la
  corbeille, surlignages en lecture seule.
- **Actions en masse** : la sélection construit une page **Revue de
  l'action** — compteur exact, désélection, recherche, export CSV,
  confirmation à deux niveaux pour l'irréversible.
- **Composer ⌘E** : collage d'URL, préremplissage, alerte de doublon.
- **Palette ⌘K** : bookmarks, collections, étiquettes et vues au clavier.
- **Nettoyage** : tableau de bord (compteurs, fraîcheur, scans SSE
  annulables) et six vues de traitement — liens morts, redirections,
  doublons, non-taggés, collections vides, corbeille.
- **Vue des étiquettes** : renommer, fusionner, supprimer.
- **Les collections se repèrent à leur couleur.** Dans la barre latérale,
  chaque entrée est une bande dans la teinte de sa collection, portant son
  icône Raindrop — ou un dossier teinté quand elle n'en a pas, y compris
  si la vignette distante ne se charge pas.
  - **Une couleur par famille** : la collection principale la décide, ses
    sous-collections en héritent. Elles s'en distinguent par un lavis plus
    léger et par leur bande, qui démarre sous l'icône de leur mère.
  - **Chaque famille a sa propre teinte**, assez éloignée des autres pour
    se lire. Vos couleurs Raindrop se pressaient dans deux zones du cercle
    chromatique — deux collections étaient à un dixième de degré l'une de
    l'autre — et les teintes sont donc redistribuées en gardant leur
    ordre : une couleur peut s'éloigner franchement de celle réglée dans
    Raindrop, seul son rang est conservé.
  - Les teintes restent **pastel** quelle que soit la vivacité de la
    couleur d'origine, et le texte garde partout un contraste confortable.
  - **Au survol**, la bande s'entoure d'un trait de sa teinte et son ombre
    s'ouvre, en 140 ms — rien ne se déplace, et la transition disparaît si
    le système demande moins d'animation.
  - **Le survol explore, le clic fixe** : survoler une collection déplie
    ses sous-collections le temps qu'on y passe ; cliquer la collection ou
    son chevron les garde ouvertes, et le clic suivant les referme.
- **Deux envois valent un.** Une double validation rapide créait deux fois
  le même signet, ou lançait deux renommages d'étiquette dont le second
  portait sur un nom qui n'existait plus. Renommer une étiquette vers le
  nom qu'elle porte déjà ne déclenche plus rien non plus.
- **Une URL collée en majuscules est analysée** comme les autres : elle ne
  l'était pas, donc ni titre prérempli, ni alerte de doublon.
- **Le sidecar ne suppose plus les formes.** Une collection sans
  identifiant dans la réponse MCP rendait 200 avec un `id: undefined` —
  elle rend désormais 502 avec la raison. Après un vidage de corbeille,
  la mémoire des origines est purgée : tout ce qu'elle gardait pointait
  vers des signets qui n'existent plus. Un échec d'écriture de cette
  mémoire (disque plein…) laisse désormais une trace au journal — il reste
  silencieux pour l'appelant, comme le veut le contrat. Et la lecture des
  flux de progression tient les fins de ligne CRLF et les données en
  plusieurs lignes que le protocole autorise.
- **La chute du sidecar ne se tait plus.** La bannière d'état ne savait
  dire que « pont MCP cassé » — quand le sidecar ENTIER était injoignable,
  son propre sondage échouait et elle se taisait, précisément quand tout
  était perdu. Un diagnostic propre lui est dédié, avec un bouton pour
  relancer le sondage.
- **Les vues de traitement sont navigables au clavier** sans un arrêt de
  tabulation par contrôle : la ligne est l'arrêt, Enter y entre et tabule
  ses actions (Restaurer, remplacer une URL, supprimer), Échap rend la
  ligne.
- **Un échec de chargement se dit.** La liste, les étiquettes et les vues
  de nettoyage affichaient « Rien ici » quand une requête échouait —
  « cette collection est vide » là où la vérité était « je n'ai pas pu
  regarder ». Elles montrent désormais l'erreur et un bouton pour
  réessayer.
- **Navigation au clavier** : chaque zone ne prend qu'un arrêt de
  tabulation au lieu d'un par ligne, et les flèches y circulent — y
  compris en deux dimensions dans la mosaïque. →/← déplient une
  collection, Entrée ouvre la fiche, l'espace coche et passe à la ligne
  suivante, Échap rend la main. Le focus clavier se voit — un anneau —,
  le clic ne montre rien.
- **Vue d'une collection parente** : cliquer une collection qui a des
  sous-collections montre ses signets directs, puis une section par
  sous-collection — chacune avec son intertitre, son compte exact et un
  « Voir les N » vers la collection entière. Les contrôles restent en
  tête, uniques.
- **Arbre pliable et rangé** : les collections se lisent en ordre
  alphanumérique naturel (« 10 - SERVEURS » après « 9 », pas entre « 1 »
  et « 2 »), et la barre latérale ne déplie un parent qu'au survol.
- **Déplacement par glissement** : tirer un signet — ou toute une
  sélection — sur une collection de la barre latérale l'y range. Un
  fantôme dit ce qu'on transporte, la collection visée s'allume, et la
  corbeille n'accueille rien : y glisser un signet l'effacerait d'un
  geste, alors que la mise à la corbeille est un verbe que l'on nomme.
- **Bannières dégradées** : pont MCP tombé, hors-ligne.

#### Application macOS — shell Tauri — plan 3/3 (2026-09-17)

- **Raindrop GUI est une application.** Une fenêtre s'ouvre, lance son
  service local et l'arrête en partant — par ⌘Q comme par SIGTERM.
- **Premier lancement** : le jeton d'API se saisit une fois, est vérifié
  auprès de Raindrop — le compte détecté s'affiche — puis rejoint le
  **trousseau macOS**, dans le même enregistrement que le développement.
- **Si Node manque, l'application peut l'installer.** L'écran d'accueil
  propose « Installer Node » : téléchargement du tarball officiel épinglé
  (LTS 22), somme SHASUMS256 vérifiée avant toute extraction, installation
  dans le dossier de données de l'application — aucun droit administrateur.
  Une fois posé, le runtime géré passe devant le PATH. Les instructions
  manuelles restent le repli (hors-ligne, refus).
- **Un service local éphémère** : le token Bearer de l'API locale est
  régénéré à chaque lancement et jamais écrit sur disque ; un sidecar
  survivant d'un crash précédent est terminé, pas réutilisé — un ancien
  token rend 401, proprement.
- **Les écrans d'attente ont des issues** : « Réessayer » rejoue la
  séquence (il ne se contente pas de relire l'état qui a échoué), et
  « Saisir un autre jeton » reste la porte quand un jeton refusé est déjà
  au trousseau.
- **La bibliothèque n'apparaît que prête** : la validation du jeton
  attend que le pont MCP soit connecté — la course du premier lancement
  (« MCP indisponible » à chaque validation) est morte.
- **Réglages (⌘,)** : l'état de la connexion au pont Raindrop, le
  remplacement du jeton sans repasser par l'écran d'accueil, et la
  déconnexion — qui efface le jeton du trousseau et arrête le service
  local. Un jeton que Raindrop refuse le dit sur place, sans fermer
  l'écran ; une panne du service, elle, ramène à l'écran d'accueil, qui
  porte les issues.
- **Le compilateur** (`npm run build:app`, `npm run release`, inspiré du
  cliquet de StarHubTH) : vérifications qui échouent en deux secondes,
  cliquet de tailles, tests, puis contrôle du bundle — le sidecar est-il
  vraiment embarqué, le MCP à la version épinglée dedans. Livraison en
  `.app` et `.dmg`.

#### Conception et outillage

- Spécification de conception Phase 1 (2026-09-15) et sa relecture
  critique ; spécification de sauvegarde (2026-09-16), en attente de
  validation.
- `docs/DESIGN.md` — direction visuelle, qui **fait foi sur l'apparence** :
  symbolique des couleurs, signalétique de collection, états, densités,
  jetons, signalétique de la nature du contenu.
- `tools/check_sources.py` — veille des sources externes (le pont MCP
  épinglé est **archivé en amont**, son candidat de reprise est évalué
  sans migration décidée).
- Conventions : `CLAUDE.md`, `docs/DOMAINE.md`, `docs/ROADMAP.md`,
  `scripts/dev-sidecar.sh` (token lu du trousseau macOS) — 2026-09-15.
- Licence propriétaire, tous droits réservés (2026-09-16).

#### Sauvegarde locale de la bibliothèque (2026-09-18)

- **Réplication complète des métadonnées** dans un dossier choisi :
  instantanés horodatés (JSONL brut, fidèle au format de l'API), corbeille,
  arborescence complète des collections, surlignages et profil. Chaque
  instantané est autonome — l'incrémental ne produit pas un delta, sinon la
  rotation effacerait un maillon et rendrait illisibles tous les suivants.
- **Balayage complet réconcilié par identifiants**, et non par cardinalité :
  une suppression concurrente décale la pagination et fait sauter un élément,
  ce qu'un simple compte ne voit pas. Éprouvé en réel sur 12 210 signets en
  2 min 19.
- **Rafraîchissement incrémental** à repère temporel, avec page de
  recouvrement (l'ordre entre éléments de même seconde n'est pas garanti
  stable d'une requête à l'autre).
- **Manifeste atomique et rotation** : 7 derniers jours, puis une sauvegarde
  par semaine. La dernière sauvegarde valide n'est jamais évincée.
- **Archivage des copies permanentes Pro**, avec purge des orphelines et
  budget borné.

#### Le dossier de sauvegarde se choisit depuis l'application (2026-09-18)

- **Dialogue natif** dans les Réglages ; le chemin est retenu côté shell, et
  le webview ne nomme jamais un chemin d'écriture.
- **Panneau Sauvegarde** : chemin, dernière sauvegarde, instantanés, archives,
  progression en **compteur nommé** plutôt qu'en barre — le rejeu d'un
  balayage ramène le numérateur à zéro, ce qu'une barre traduirait en recul
  inexplicable.
- **La première sauvegarde est explicite** : choisir un dossier ne déclenche
  rien. L'automatisme des 24 h ne s'applique qu'ensuite.
- **Archivage sur sélection** via la Revue de l'action, depuis la liste ou la
  vue Liens morts. La Revue annonce avant d'agir combien de copies partent,
  combien sont déjà archivées, pour quel volume et quelle durée.
- **Marqueur « Archivé »** à trois états, distinguant l'archive locale de la
  copie permanente qui vit chez Raindrop.

#### La vue Tags se traverse au clavier (2026-09-19)

- **Elle demandait plus de mille deux cents arrêts de tabulation.** 317
  étiquettes à quatre contrôles chacune, et aucune navigation par zone : la
  traverser au clavier était impraticable. Elle ne prend plus qu'**un** arrêt,
  les flèches y circulent, Entrée ouvre les contrôles d'une ligne et Échap les
  referme — le comportement déjà en place dans la barre latérale, la liste et
  les vues de Nettoyage.

#### Les liens morts se voient enfin dans la liste (2026-09-19)

- **Un lien mort, une redirection ou un doublon borde désormais sa ligne**
  dans la liste principale, la mosaïque et la vue Collection. La marque
  existait dans le code depuis des semaines, sans personne pour l'alimenter :
  le diagnostic ne se voyait que dans les vues de Nettoyage, jamais là où
  l'on passe son temps.
- Une ligne ne porte qu'**une** marque, et « mort » l'emporte sur
  « doublon » : un lien cassé ne se répare pas en rangeant.
- **L'absence de marque ne certifie rien**, et c'est écrit dans la direction
  visuelle : elle recouvre « vérifié sain », « jamais vérifié » et « périmé ».
  La liste n'est pas un bilan de santé — le Nettoyage l'est, et lui dit
  honnêtement ce qui n'a jamais été mesuré.

#### Passe design — la barre de sélection (2026-09-19)

- **« Tout désélectionner » existe.** Une sélection ne pouvait pas se défaire
  autrement qu'en décochant chaque signet un par un. La commande vit en fin
  de barre, après les actions : elle défait, elle n'engage rien.
- **La barre ne s'affiche plus sur un ensemble vide.** Garder une sélection en
  changeant de vue est voulu ; mais arriver dans une collection qui n'en
  contient aucun montrait une barre « 0 sélectionnés » offrant corbeille et
  archivage sur du vide. La garde porte désormais sur ce qui est réellement
  actionnable ici.
- **Les étiquettes rognées restent lisibles.** Dans une ligne étroite, les
  pilules se comprimaient toutes ensemble jusqu'au moignon ; elles sont
  désormais rognées entières.

#### Barres de progression et temps restant (2026-09-19)

- **Les trois travaux longs — analyse, sauvegarde, archivage — montrent une
  barre et une estimation du temps restant.**
- **Une barre par ÉTAPE, jamais une barre du job entier.** Une analyse de liens
  en compte deux (lecture de la bibliothèque, puis vérification), une
  sauvegarde cinq, aux totaux sans rapport : une barre unique y sauterait en
  arrière sans explication. Chaque barre mesure l'étape que la phrase au-dessus
  d'elle nomme — et le nom de l'étape s'affiche désormais aussi pendant
  l'analyse, où il manquait.
- **L'estimation vient du débit observé**, jamais d'une durée écrite en dur :
  un réseau lent, une reprise après quota ou une bibliothèque deux fois plus
  grande la corrigent d'eux-mêmes. Elle se tait tant qu'elle ne vaut rien —
  mieux vaut ne rien annoncer qu'un temps calculé sur deux mesures collées — et
  s'exprime en ordres de grandeur, la précision à la seconde étant une
  exactitude qu'elle n'a pas.
- Un travail sans total connu n'affiche **aucune** barre : figée ou inventée,
  elle mentirait.

#### Filtre par plusieurs étiquettes (2026-09-19)

- **Une étiquette cliquée entre dans le filtre ; recliquée, elle en sort.**
  Jusqu'ici le clic *remplaçait* la recherche par `#tag` : une seconde
  étiquette écrasait la première, et il n'existait aucun moyen de croiser
  deux étiquettes. Le geste est le même partout — ligne de liste, fiche,
  vue Collection, vue Tags, barre latérale, palette ⌘K.
- **Les étiquettes retenues se lisent en rangée sous la recherche**, chacune
  retirable d'un clic, avec un « et » entre elles et un « tout retirer » à
  partir de deux. La pilule retenue **inverse ses valeurs en gardant sa
  teinte** : son rôle change, pas son identité.
- **La vue Tags sait filtrer sur les cases cochées** — elles ne servaient
  qu'à la fusion, alors que c'est le seul endroit de l'application qui
  ressemblait déjà à « cocher plusieurs étiquettes ».
- Le filtre vit dans un champ `tags` à part, composé en termes `#"…"` **par
  le sidecar** : le front ignore la syntaxe de recherche de Raindrop, et une
  étiquette se retire sans chirurgie de chaîne.

**Mesuré en réel avant d'écrire** (12 210 signets, lecture seule) : les
étiquettes s'intersectent (`#webdesign` 1713, `#code` 886, les deux **113** ;
trois → 1), l'opérateur ignore la casse, les guillemets sont transparents —
et **l'union n'existe pas** (`#a OR #b` rend 60, « OR » étant lu comme un mot).
L'interface ne propose donc aucun choix ET/OU : il n'y a rien derrière.
Vérifié ensuite de bout en bout à travers le sidecar : mêmes chiffres, au
signet près, y compris croisé avec le filtre de domaine.

#### Les trois dettes de taille, soldées (2026-09-19)

- **`runtime.rs` et `node.rs` étaient à 400 lignes pile** — le plafond dur :
  la prochaine ligne ajoutée dans l'un ou l'autre faisait échouer tout build.
  Découpés à leurs frontières naturelles **avant** la retouche, comme le veut
  la règle : la vérification SHASUMS dans `verification.rs`, la liste des
  endroits où chercher Node dans `candidats.rs`. 66 tests Rust au vert.
- **`sauvegarde.ts` au-dessus de la cible** : son contrat — quatre interfaces
  documentées — quitte l'orchestration pour `contrat-sauvegarde.ts`, que les
  consommateurs qui ne font que parler de sauvegardes importent sans la
  fabrique. 328 → 280.

#### La mosaïque remplit son panneau (2026-09-20)

- **Les tuiles s'étirent pour occuper toute la largeur** : les colonnes
  étaient fixes à 221 px, le reliquat du panneau restait vide sur la droite.
  221 px devient un plancher, et la vignette garde son ratio à toute
  largeur. Arbitrage renversé — la largeur exacte était délibérée, DESIGN.md
  §8 porte le renversement.

#### Le retour d'usage sur les vues de Nettoyage (2026-09-20)

- **L'écran des doublons dit vrai après une suppression** : les copies
  corbeillées sortent des groupes immédiatement, et un groupe réduit à un
  exemplaire cesse d'être présenté comme un doublon — sans re-scan.
- **« Corbeille de la sélection (n) »** : des copies cochées dans
  *plusieurs* groupes partent en une seule Revue, chacune vers le gardé de
  son groupe. Les non-taggés ont aussi leur corbeille, à côté d'Étiqueter.
- **Un bouton Retour** sur chaque vue de traitement et dans la Revue —
  verrouillé pendant qu'un travail court.

#### L'en-tête plein-fond et le shell poli (2026-09-20)

- **Les pastilles macOS se posent sur notre en-tête** (`titleBarStyle:
  "Overlay"`), qui reste le nôtre — même surface, même filet, aucun chrome
  simulé. Les vides de l'en-tête traînent la fenêtre ; les contrôles restent
  des contrôles. La forme est écrite dans DESIGN.md §8bis.
- **Le thème `system` suit l'OS à chaud** : basculer macOS bascule
  l'application, sans rechargement. Un mode forcé (clair ou sombre) n'écoute
  pas — l'OS n'écrase pas un choix.
- **`prefers-reduced-motion` est respecté partout**, plus seulement sur la
  barre latérale : qui demande moins d'animation garde tous les états, sans
  mouvement.
- **Le premier rendu naît dans la surface de l'application**, pas dans le
  blanc WebKit (en sombre, l'éclair initial demeure — gardé pour quand il
  dérange).
- **Deux glyphes originaux** au trait de la maison : corbeille et restaurer,
  posés sur les seuls verbes qui détruisent ou exécutent.

#### Les vues de Nettoyage deviennent actionnables (2026-09-19)

- **Tout sélectionner (page)** et **mettre à la corbeille** depuis les liens
  morts — le même chemin que la liste principale : Revue, réversible,
  restaurable à l'origine.
- **Les doublons se trient.** Cases sur chaque copie, « Garder le meilleur »
  (la plus ancienne — l'original ; https en départage), corbeille du groupe,
  et **« Trier les doublons » global** d'un coup vers une seule Revue. Garde
  structurelle : **le dernier exemplaire d'un groupe ne peut pas être coché**
  — un groupe garde toujours un représentant.
- **Rien de ce qui distingue une copie ne meurt avec elle** : ses étiquettes
  remontent dans le gardé avant la corbeille (consolidation en job,
  progression visible). Les surlignages restent dans les copies — la
  corbeille est réversible, et le Phase 1 les tient en lecture seule.
- **Étiqueter les non-taggés** depuis leur vue, en masse, via la Revue.
- **Un tiers du flou était du bruit** : 163 des 551 signets flous étaient
  groupés par le seul titre d'interstitiel « Weiterleitungshinweis », à
  travers des pages sans rapport. Ces titres ne groupent plus — correction
  effective immédiatement, sans re-scan.

#### Le typecheck couvre désormais les tests (2026-09-19)

- `tsconfig.json` sert aussi de config de build, il excluait donc tests et
  tooling — et `npm run typecheck` avec lui. `tsconfig.check.json` reprend le
  même périmètre sans ces exclusions, chaîné dans `typecheck` : une erreur de
  type dans un `*.test.ts` casse désormais le typecheck (prouvé en plantant
  une erreur et en la voyant vue).
- **Les 30 erreurs que la cécité cachait étaient toutes réelles** : imports
  depuis un module qui n'exporte pas le symbole (tuant l'inférence des
  paramètres voisins), chemins erronés, helpers annotés d'un type qu'ils ne
  tenaient pas, fixtures incomplètes — et un type de production contredisant
  son propre runtime : `acquireLock` refusait `pid` que la transmission
  réelle honore et qu'un test dépend pour simuler un sidecar mort.

### Modifié

- **Principe d'épure — « l'écran ne surcharge jamais »** (DESIGN.md §9,
  2026-09-17). Seuls les contrôles nécessaires au geste courant sont
  posés ; le reste est révélé au survol ou au focus, ou nulle part.
  Appliqué à l'existant :
  - la barre de liste ne garde que trois commandes — recherche, tri,
    affichage ; **domaine et dates se replient** dans un panneau que
    l'icône de réglages déplie, et qui refuse de se replier tant qu'un de
    ses filtres est actif ;
  - le **tri devient un bouton-état** qui nomme son tri courant ;
  - la bascule liste/mosaïque, **deux boutons texte pour un seul geste**,
    devient une icône unique nommée par sa destination ;
  - le **favori se réduit à l'étoile** ; « Ouvrir » disparaît, la ligne
    d'adresse étant déjà le lien ;
  - les **compteurs à zéro** sortent de l'écran, comme les puces des
    natures absentes de la vue et la section des surlignages vide ;
  - les verbes ne sont plus répétés entre un champ et son bouton.

  Toute commande réduite à une icône porte son nom accessible : l'épure
  ne déplace pas sa dette vers l'accessibilité.

### Ajouté

#### Ergonomie (2026-09-24 — détail : `docs/audit-ergonomie-2026-09-24.md`)

- **La fiche édite les étiquettes et la collection** d'un signet : ajouter
  ou retirer une étiquette, changer de collection, sans passer par la
  sélection et la Revue.
- **Maj-clic** coche une plage de signets ; « Tout sélectionner » dans la
  barre de sélection.
- **Un glisser-déposer se dit** (« 2 signets déplacés »), et se défait d'un
  clic quand c'est sûr.
- **Le mode liste/mosaïque et le tri sont retenus** d'une collection à
  l'autre et d'une session à l'autre ; la recherche dit dans quelle
  collection elle cherche.

#### Ergonomie — les propositions implémentées (2026-09-24)

- **« Déplacer » revient dans la barre de sélection** (spec §115) : une
  destination, un bouton — déplacer plusieurs signets se fait enfin au
  clavier. Dans la corbeille, il sort les signets vers la collection
  choisie, y compris ceux dont l'origine est inconnue.
- **La corbeille et le déplacement depuis la sélection s'exécutent
  aussitôt**, suivis d'un avis et de son « Annuler » — plus de détour par
  la Revue pour un geste qui se défait (spec §4.3 amendée). L'étiquetage et
  l'archivage restent en Revue.
- **Historique de navigation** : ⌘[ et ⌘] (ou ⌘← et ⌘→ hors d'un champ)
  pour revenir à la vue précédente et y retourner.
- **⌘R relit** ce que le site Raindrop a pu changer.
- **La dernière collection ouverte est rouverte au lancement.**
- **Touches sur la ligne active** : ⌫ met à la corbeille (avec Annuler),
  F bascule le favori, E ouvre la fiche en édition.
- **La fiche se redimensionne** en tirant son bord gauche (ou avec ← et →
  sur ce bord) ; sa largeur est retenue. Double-clic : largeur d'origine.

### Corrigé

#### Optimisation (2026-09-24)

- **L'analyse des liens ne fige plus le service local.** Le cache se
  réécrivait tous les 20 liens vérifiés : mesuré à la taille réelle, 6 Mo et
  55 ms de blocage à chaque fois — environ 34 s de gel cumulé et 3,6 Go
  écrits par analyse complète. Il s'écrit au plus toutes les 15 s.
- **La seconde analyse ne relit plus la bibliothèque** si la première vient
  de le faire (dans les 10 minutes, sans modification entre-temps) : environ
  2 min 15 et 245 requêtes épargnées sur 12 000 signets.
- **La fiche s'ouvre instantanément** depuis la liste, au lieu d'un
  « Chargement… » ; le compte n'est plus relu à chaque navigation.

#### Les propositions de l'audit UX, implémentées (2026-09-24)

- **Un signet déjà dans la corbeille n'est plus détruit par erreur.** Un
  double clic sur « Mettre à la corbeille », ou la fiche restée à son ancien
  état, renvoyait une suppression — et chez Raindrop, supprimer depuis la
  corbeille est définitif. Le service local relit désormais le signet avant
  d'agir ; la fiche se rafraîchit et propose « Restaurer ».
- **L'analyse des liens dit ce qu'elle va envoyer** avant de partir (combien
  d'adresses, vers leurs sites), et demande confirmation.
- **Infobulles** sur tous les boutons en icône seule ; **⌘F** pour chercher,
  **Échap** pour vider la recherche ; les raccourcis sont listés dans les
  Réglages.
- **Hors ligne, les modifications ne partent plus** vers Raindrop : elles
  sont refusées avec la raison.
- « Déjà sauvegardé » ouvre la fiche du signet existant ; les dialogues
  gardent et rendent le focus ; la vue Étiquettes ne montre ses actions
  qu'au survol.

#### L'audit UX du 2026-09-23 — ce que l'écran montrait mal (détail : `docs/audit-ux-2026-09-23.md`)

- **Les boutons ressemblent à ce qu'ils sont.** « Exécuter » de la Revue
  rendait 28 px sur fond transparent (le design veut 38 px sur `sel`), le
  bouton Corbeille perdait son rouge : les primitives `.btn`/`.input`
  écrasaient tout utilitaire. Un bouton désactivé était identique à un actif.
- **Le filet « à vérifier » se voit** : son gris passait sous 3:1 sur une
  ligne sélectionnée.
- **Rien ne se perd en silence** : « Annuler » dans la fiche jette enfin le
  brouillon (Échap aussi) ; l'échec de pose d'une vue sauvegardée et celui
  d'une restauration se disent ; le compte des corbeillés sans origine
  s'affiche enfin.
- **Les erreurs disent quoi faire** au lieu de « Load failed » ou « Error:
  failed to … » ; une liste vidée par un filtre offre de les effacer ; la
  bannière hors ligne ne promet plus des écritures « désactivées ».
- **Un mot par chose** : signet, étiquette, « Mettre à la corbeille »,
  « Retirer de N signets ». Palette ⌘K : les commandes se filtrent, « aucun
  résultat » se dit. Réglages et palette sont des dialogues nommés.

#### L'audit du 2026-09-23 — suppressions définitives, instantanés faux, pagination (détail : `docs/audit-2026-09-23.md`)

- **Plus aucune suppression définitive hors de la frappe SUPPRIMER.**
  Déposer un signet déjà en corbeille sur « Corbeille » le supprimait
  DÉFINITIVEMENT (supprimer depuis la corbeille l'est, chez Raindrop), son
  origine écrasée ; `DELETE ?from=-99` aussi. Le sidecar refuse désormais,
  comme `/bulk` refuse un `update` sans ids (il viserait toute la
  bibliothèque), `tags: []` (retirerait toutes les étiquettes) et un DELETE
  en -99. La route du nettoyage GLOBAL de collections est retirée.
- **« Remplacer par l'URL finale » n'est plus proposé sur un lien à
  vérifier à la main** : la finale d'un 401/403 est souvent une page de
  connexion — le clic l'écrivait dans le signet.
- **Une sauvegarde incrémentale n'est plus déclarée valide avec des
  signets dans leur état d'avant** : après plus de 1 000 modifications (un
  renommage d'étiquette très portée), elle bascule en balayage complet et
  le dit.
- **L'analyse lit la bibliothèque juste** : ni signet lu deux fois (un faux
  doublon avec lui-même), ni signet sauté pendant qu'on corbeille ; deux
  scans simultanés ne font plus échouer l'écriture du cache.
- **Les suivis de job ne restent plus figés** : un job fini avant
  l'abonnement rejoue son terme ; l'analyse en cours se dit « en cours »,
  les compteurs se relisent après une annulation.
- Et une vingtaine de corrections d'interface : la vue sauvegardée garde
  son surlignage, le composer ne donne plus à une URL le titre de la
  précédente, la palette et le filtre de domaine n'envoient plus une
  requête par frappe, la fiche restaurée se relit, changer de jeton vide
  les données de l'ancien compte, l'export CSV neutralise les formules, le
  jeton local ne paraît plus dans `ps`.

#### Les états mensongers des vues de Nettoyage (audit du 2026-09-23)

- **« Collections vides (0) » pendant le chargement ou à côté de l'échec** :
  le compteur de l'en-tête se calculait sur un arbre absent — un zéro
  inventé. Il n'apparaît plus tant que l'arbre n'est pas là.
- **« Aucune analyse n'a encore été lancée » pendant l'analyse** : `lastScan`
  ne se pose qu'à l'achèvement, donc la vue le disait tout au long d'un scan
  de liens, bouton actif — et un second clic était refusé par le sidecar
  (`SCAN_EN_COURS`) sans que rien ne s'affiche. La vue dit désormais
  « Analyse en cours » (statut `running` ou lancement en vol), sans bouton.
- **« Rien ici » avant d'avoir reçu le statut d'analyse** : un statut
  inconnu valait « déjà analysé ». Il vaut désormais « inconnu » (chargement),
  y compris quand une entrée manque — jamais un TypeError, l'app n'ayant pas
  d'ErrorBoundary.

#### La config vitest, hors de tout typecheck (audit du 2026-09-23)

- **`vite.config.ts` n'était couvert par aucun tsconfig**, et ses options de
  test partagées (`sharedTest`, un objet étalé) échappaient même à un
  typecheck dédié. Or vitest ignore une clé inconnue sans un mot : mesuré,
  `testTimout` ramène le délai de 15 s à 5 s — des tests « sensibles à la
  charge » fabriqués par une faute de frappe. `satisfies InlineConfig` et
  inclusion dans `tsconfig.check.json` : `npm run typecheck` (donc
  `build:app`) la refuse désormais.

#### Les imports morts, signalés en permanence (audit du 2026-09-23)

- **`noUnusedLocals` n'était qu'une passe manuelle**, que les plans devaient
  penser à lancer — et qui ne couvrait que le front. Côté sidecar, 5
  déclarations mortes s'étaient accumulées (`caller` dans `deps.test.ts`,
  `filtrerGeneriques` dans `analysis.test.ts`, le type `Menage` dans
  `sauvegarde.ts`, deux `afterAll`) : retirées, aucune ne cachait un test
  vidé de son objet. Le drapeau vit désormais dans `tsconfig.front.json` et
  `tsconfig.check.json` : le typecheck, donc `build:app`, les refuse.

#### Le bouton invisible, le remplacement qui ne remplaçait pas, les morts qui respirent (2026-09-22)

- **« Remplacer par l'URL finale », « Restaurer » et « Supprimer la
  collection » n'étaient pas des boutons** : un `<button>` sans classe, le
  preflight de Tailwind le rend en texte nu — sans affordance, et rogné par
  l'overflow de la ligne dès qu'une adresse était longue (« le bouton est
  invisible ou coupé », constaté en réel). La surface `btn` (le précédent de
  la ligne Wayback) sur les trois ; l'URL des liens morts se tronque
  désormais au lieu de pousser le lien hors du cadre.
- **La ligne de redirection montre les deux URLs pleine largeur, chacune sur
  sa ligne** (demande de l'utilisateur) : titre et verdict en tête, l'origine
  dessous, la finale sous sa flèche — comparer caractère par caractère est le
  travail (DESIGN §7, §8 documente l'exception). Le bouton vit hors de la
  colonne tronquée ; sans URL finale (verdict transport reclassé), plus de
  bouton dont le clic sortait en silence.
- **« Remplacer par l'URL finale » ne remplaçait RIEN** : le client REST
  direct envoyait `{url}` — le champ documenté de l'API est `link` — et
  jugeait au seul statut HTTP. Sondé en réel le 2026-09-22 : 200,
  `result: true`, signet inchangé — un succès inventé, la classe du défaut
  `-99` du 2026-09-20. Le corps de la réponse est désormais vérifié
  (`result` ET `item.link` exact) ; tout écart est une erreur nommée, la
  ligne reste et le dit. Même durcissement pour la **restauration** : un
  `result: false` explicite de l'API est désormais un échec — garde
  volontairement tolérante (corps vide ou inconnu reste un succès), la
  forme de réponse de `PUT /raindrops` n'étant pas documentée et la voie
  étant vérifiée en réel ; le compte `restored`, lui, reste déclaré.
- **Un échec transport n'est pas un lien mort** : DOMAINE.md limite le « mort »
  à 4xx/5xx, DNS inexistant, timeout et connexion refusée — le code classait
  `dead` tout autre échec réseau (reset, TLS, protocole : protections
  anti-bot, certificats expirés ou auto-signés, HTTP/2 capricieux). 367
  verdicts réels changeaient de catégorie — un site actif y était « mort »,
  signalé à l'usage. Reclassés `indeterminate` au check ET à la lecture des
  caches existants (même précédent que le filtre des groupes génériques),
  sans re-scan : liens morts 1899 → 1532, « à vérifier à la main »
  1061 → 1428.

#### La lecture qui télécharge (2026-09-22)

- **Cliquer un signet à copie permanente nommait une « disparition »
  mensongère** : le clic inversé ouvrait la lecture sans lancer le
  téléchargement — le flux vivait dans la fiche (`ActionsLecture`) — et la
  requête de contenu rendait `ARCHIVE_ABSENTE` : « L'archive a disparu
  entre l'affichage de la fiche et votre clic », pour une archive qui
  n'avait jamais existé localement (5 archives pour 12 210 signets à
  copie prête). La lecture conduit désormais le téléchargement elle-même :
  progression nommée, échec nommé, refetch au terme, arrêt budget nommé
  sans reboucler. Trouvé en vérification réelle de l'app.
- **Le bouton « Fermer la lecture » se calait à gauche** pendant le
  chargement et sur les états d'échec : il reste à droite dans tous les
  états.

#### La fenêtre qui ne se traînait plus, et les images en plusieurs exemplaires (2026-09-21)

- **La fenêtre ne se déplaçait plus** depuis l'en-tête plein-fond :
  `data-tauri-drag-region` y était bien posé, mais la permission
  `core:window:allow-start-dragging` manquait aux capabilities — l'`invoke`
  du script injecté de Tauri était refusé par l'ACL et la promesse rejetée
  n'avait aucun lecteur : aucun message, nulle part (le double-clic aurait
  maximisé — cette permission-là est, elle, dans le défaut). Ajoutée, avec
  preuve runtime par sonde (`DRAG-OK` à l'origine réelle).
- **La lecture répétait les images** : `extraireBlocs` hissait les images
  d'un conteneur (`querySelectorAll`) puis y redescendait — une image
  sortait une fois par ancêtre conteneur, plus une comme enfant direct
  (trois exemplaires à deux niveaux de `<div>`, la structure ordinaire des
  archives). Extraction mono-passe, à la Karakeep ; les images internes à
  un bloc sortent avant le texte de ce bloc et ne sont plus perdues quand
  le bloc est enfant direct de la racine.

#### La corbeille qui ne corbeillait pas, et le drag qui sélectionnait (2026-09-20 → 2026-09-21)

- **La corbeille des doublons ne faisait RIEN** : le bulk delete partait avec
  la corbeille comme *source* au lieu de « Tous » — Raindrop ne trouvait rien
  à supprimer et répondait quand même « succès » ; des signets « corbeillés »
  restaient intacts, sans la moindre erreur, et le test affirmait la valeur
  fautive. Réparé (source « Tous ») et **la Revue dit désormais le terme** du
  tri (copies corbeillées, étiquettes récupérées, échecs nommés).
- **Rien ne sortait de la corbeille par glisser-déposer**, même schéma : la
  source du bulk move est l'endroit d'où l'on tire — depuis la corbeille,
  elle vaut -99, et déposer sur une collection restaure vers elle.
- **Les puces de nature (Liens / Articles / Images…) ne filtraient rien** :
  deux défauts superposés — le paramètre `media` du pont est un paramètre
  mort comme `domain` (le filtre se compose en opérateur `type:` dans la
  recherche), **et** le clic lui-même ne partait jamais : WebKit ne focus pas
  les boutons, le mousedown de la puce retirait la rangée avant le mouseup
  (mesuré dans le vrai webview ; le mousedown ne vole plus le focus).
- **Le glisser-déposer sélectionnait le texte des zones traversées** (barre
  latérale, fiche) : WebKit ignore la forme standard de `user-select` posée
  en style inline — la garde est une feuille de style aux deux formes,
  mesurée dans le vrai webview.
- **Le clic ouvre la fiche dans toutes les vues du Nettoyage** (doublons,
  liens morts, redirections, corbeille) — aucune ligne n'était activable.

#### La moisson de l'audit fichier par fichier (2026-09-20)

Relecture de ~60 fichiers (front, sidecar, shell Rust) — constats consignés
dans `docs/audit-2026-09-20.md`. Les corrections :

- **La file d'appels n'est plus imbricable.** Une tâche en vol qui soumet
  `file.run` gelait la file entière en silence — la sous-tâche attendait un
  créneau que l'englobante ne rend qu'après elle. La garde
  (`AsyncLocalStorage`) en fait une erreur claire au lieu d'un deadlock.
- **Un second scan lancé pendant un autre répondait 400 « saisie
  invalide »** : le message écran était juste, le code mentait — c'est un
  conflit d'état, il répond 409 `SCAN_EN_COURS`.
- **Un diagnostic orphelin se DIT** : une URL dont plus aucun signet connu
  ne porte (corbellé, supprimé) sort marquée à l'écran et reste hors des
  actions de masse — sur un identifiant disparu, elles ne peuvent plus
  aboutir.
- **Le suivi d'un scan se coupe au démontage** du composant qui le lisait ;
  le job sidecar, lui, continue et se ré-adopte au retour dans la vue.
- **La première requête d'une vue ne rend plus un virtualiseur muet** :
  chargement, erreur, vide et contenu se disent chacun, dans cet ordre.
- **Les couvertures de la mosaïque se chargent paresseusement**
  (`loading="lazy"`) : 12 210 tuiles ne tirent plus leurs images d'un bloc.
- **Au retour de fenêtre, la liste ne se refetchait pas en bloc** : le défaut
  v5 de react-query relançait TOUTES les pages chargées à travers la file
  550 ms — une fiche restait en « Chargement… » pendant que la liste se
  rattrapait. La fraîcheur continue reste explicite (statut, jobs) et les
  écritures invalident.
- Cache d'analyse : la taille de page fait partie de la clé des résultats
  paginés ; dashboard et vue des doublons partagent UNE copie du payload au
  lieu de deux ; une écriture de cache jamais relue est retirée.
- Divers : les étiquettes du bulk sont parsées une fois et lues par le
  bouton et son gestionnaire ; la ligne de détail porte la teinte de
  sélection ; `trousseau::effacer` n'est plus signalé mort (la
  déconnexion l'appelle) ; les tests de `/unrestore` et du dedupe sortent
  dans leurs fichiers (plafond dur de 400 lignes).

#### Le champ Domaine ne filtrait rien (2026-09-17)

- **La bibliothèque entière revenait**, quel que soit le domaine demandé : le
  pont MCP envoie `domain` en paramètre d'URL, que l'API Raindrop ignore. Le
  filtre est désormais composé dans la recherche, où il existe vraiment. La
  saisie est normalisée au passage — minuscules, sans schéma, sans `www.`, sans
  chemin — car l'opérateur exige le domaine exact et rend zéro **sans
  erreur** pour toute autre forme : coller une URL donnait un écran vide
  que rien n'expliquait. Mesuré de bout en bout : 12 210 → 64.

#### Nettoyage — sept défauts, tous mesurés (2026-09-19)

- **Un lien mort partagé par plusieurs signets n'apparaissait qu'une fois.**
  Les résultats d'analyse étaient rangés par adresse, pas par signet : sur la
  bibliothèque réelle, 430 signets partagent une URL au caractère près, soit
  jusqu'à **242 signets morts invisibles**. On réparait celui qu'on voyait, les
  autres restaient morts et rien ne l'aurait jamais signalé.
- **« Liens morts : 0 » ne s'affiche plus quand aucune analyse n'a tourné.**
  Trois compteurs se lisaient comme un bilan de santé là où personne n'avait
  regardé ; les vues disaient « Rien ici », c'est-à-dire « plus rien à
  réparer ». Elles annoncent maintenant l'absence d'analyse et portent le
  bouton qui la lance.
- **Une analyse en cours se suit et s'annule même après avoir quitté la vue.**
  Elle devenait invisible **et inarrêtable** : sur 12 210 liens, c'est long.
- **« À vérifier à la main » a son compteur et sa vue.** Les liens rendus
  indéterminés par un anti-bot ou un quota (401/403/429) existaient dans le
  code et dans la doctrine, mais rien ne les montrait — ni morts, ni sains,
  ni visibles.
- **Le compteur de doublons dit les deux nombres.** « 414 » se lisait
  « 414 signets en double » ; ce sont 414 groupes pour **1 032 signets**, dont
  **618 copies retirables** — le seul nombre qui dise ce qu'on gagne à
  nettoyer, et il n'apparaissait nulle part.
- **Une même adresse n'est plus vérifiée une fois par signet** : 11 968
  adresses distinctes pour 12 210 signets, soit 242 requêtes épargnées sans
  qu'aucun signet perde son diagnostic.
- **Une analyse interrompue reprend où elle en était, et le dit.** Elle le
  faisait déjà en silence, sous un écran qui annonçait « Dernier scan :
  jamais » au-dessus de milliers de liens déjà vérifiés.

#### Les archives : mémoire, budget et silence (2026-09-19)

- **Une copie permanente volumineuse ne passe plus entière en mémoire.** Elle
  était chargée d'un bloc puis recomprimée — deux allocations de 160 Mo pour la
  plus grosse mesurée. L'écriture se fait en flux, et par un fichier temporaire
  renommé à la fin : une connexion qui tombe ne laisse jamais une archive
  tronquée qui se présenterait comme bonne.
- **L'archivage s'arrête quand le budget est plein**, au lieu d'écrire jusqu'à
  1,6 Go d'un seul geste que l'éviction rongerait aussitôt. Les signets
  restants sont annoncés comme **non traités**, pas comme des échecs : ils
  n'ont pas raté, ils n'ont pas été essayés.
- **Le ménage des archives ne se fait plus en silence.** La purge des archives
  devenues inutiles et l'éviction faute de place tournent pendant une
  sauvegarde de fond que personne n'a demandée ; elles sont désormais comptées
  et affichées à la fin du job. Rien n'est affiché quand rien n'a été retiré.

Mesure à l'origine de ce lot : le budget de 5 Go avait été calibré sur « 2,1 Mo
par copie ». Sur les 8 875 copies réelles, la moyenne est de **3,18 Mo** (max
160,67) — le budget tient donc ~1 600 archives et non ~2 400, et l'éviction
n'est pas un cas limite mais une certitude.

#### La sauvegarde survit à un hoquet du réseau (2026-09-19)

- **Un 429 ou un timeout au milieu d'un balayage n'avorte plus le job.** Sur
  245 requêtes l'un comme l'autre sont routiniers ; jusqu'ici ils faisaient
  perdre tout le travail déjà fait, soit 2 min 20 à refaire pour un hoquet
  d'une seconde. La lecture du job est désormais enveloppée d'une reprise :
  429 → pause de 4, 8 puis 16 s ; 5xx et pannes réseau → 1, 2 puis 4 s.
- **Un jeton révoqué, lui, échoue tout de suite.** 401, 403 et 404 ne se
  retentent pas : les rejouer ferait d'une erreur claire une panne lente et
  inexplicable.
- **L'interface ne se fige pas pendant la pause** : l'attente a lieu hors du
  créneau de la file, le rang interactif passe devant comme d'habitude.
- **Annuler reste immédiat, et honnête.** La pause se dort par tranches, donc
  un « annuler » est vu en moins d'un quart de seconde ; et une erreur qui
  survient alors qu'on vient d'annuler se nomme « annulée », jamais
  « http 429 » — aux deux endroits où elle peut naître.

Lectures seulement, par construction : le module décore le canal de lecture,
qui n'expose que des GET. Rejouer une écriture dont on ignore si elle a abouti
la ferait potentiellement deux fois.

#### Interface — épure et corrections d'usage (2026-09-18 → 2026-09-19)

- **Panneaux rétractables** : la barre latérale se replie et s'en souvient ;
  le volet de détail ne s'affiche que sur un signet ouvert, et se referme par
  une croix ou par Échap. Occupé en permanence par « Sélectionnez un
  bookmark », il coûtait le tiers de la largeur utile pour ne rien dire.
- **Le texte devient l'exception** : neuf commandes passent en icône
  (pagination, éditer, enregistrer, annuler, renommer, effacer les filtres,
  fermer, exporter, choisir un dossier). Gardent leurs mots les verbes qui
  détruisent ou exécutent, et tout ce qui porte un compte — un nombre ne se
  dessine pas. Chaque icône conserve exactement le nom accessible du texte
  qu'elle remplace.
- **Poignée de déplacement** sur chaque ligne : rien n'annonçait qu'elle se
  tirait.
- **Toutes les étiquettes sont cliquables**, y compris dans la fiche et dans
  la vue Tags — une étiquette ressemble partout à la même chose, en rendre la
  moitié inerte fait douter de l'autre.
- **Lexique thématique** : de 63 à ~250 mots, **neuvième thématique
  `éducation`**, et le pluriel cesse de compter (« livres » vaut « livre »,
  « jeux vidéos » vaut « jeu vidéo »). Mesuré sur 317 étiquettes réelles :
  **75 % des étiquettes affichées sortaient grises, contre 3 % ensuite.**

#### Défauts trouvés à l'usage (2026-09-18 → 2026-09-19)

Tous trouvés **en usage réel ou sur données réelles**, aucun par la suite de
tests. C'est en soi l'enseignement de ces deux journées.

- **Les archives contenaient du HTML en clair** sous un nom `.html.gz` que
  `gunzip` refusait. L'objet S3 est annoncé `Content-Encoding: gzip`, et
  `fetch` le déplie de façon transparente : « écrire tel quel » écrivait
  5,6 Mo de clair là où l'objet stocké en fait 3,1. Le test ne l'avait pas
  vu parce que le faux serveur servait les octets gzippés **sans l'en-tête
  d'encodage** — un faux infidèle sur un seul en-tête rend aveugle le test
  qui prétend couvrir ce chemin.
- **Le compte de signets était un zéro inventé.** L'endpoint `/user` de
  Raindrop ne porte aucun compte, et un repli silencieux en fabriquait un :
  le premier lancement annonçait « — 0 signets » sur une bibliothèque de
  12 210. Le compte se dérive maintenant d'une lecture réelle, et reste
  **absent** plutôt que nul s'il est indisponible.
- **Un signet sans identifiant numérique était perdu en silence** — et
  définitivement : le rafraîchissement incrémental faisait avancer son repère
  temporel, donc l'élément n'aurait plus jamais été relu, puis le jetait faute
  de clé. La fusion le jetait aussi. Les deux le conservent désormais.
- **Les dossiers de sauvegarde orphelins fuyaient.** Un balayage interrompu
  laissait ~11 Mo que rien ne ramassait, et un manifeste corrompu rendait tous
  les dossiers antérieurs définitivement inatteignables. Une même
  réconciliation règle les deux : `meta.json` tranche — présent, l'instantané
  est ré-adopté ; absent, le dossier est ramassé, et c'est journalisé.
- **La sentinelle du défilement infini redemandait la même page cinq fois.**
  Mesuré dans la fenêtre Tauri. Son observateur est recréé à chaque rendu, or
  charger une page en provoque un : elle se réarmait et rappelait. La file du
  sidecar étant séquentielle, ces doublons affamaient le reste de l'écran —
  une fiche restait en « Chargement… » pendant que la liste se rattrapait.
- **Une fiche bloquée enfermait l'utilisateur** : le bouton de fermeture ne
  vivait que dans le rendu principal, absent des états de chargement et
  d'erreur.
- **L'icône des Réglages était un soleil** — un cercle et huit rayons droits,
  le même dessin que la bascule de thème posée juste à côté.
- **« 1 instantanés conservés »** : le dictionnaire ne savait pas accorder en
  nombre. Il le sait, avec la règle française — le singulier vaut pour 0 comme
  pour 1.
- **Aucun chiffre mesuré n'est plus écrit en dur dans l'interface** : une
  durée relevée sur une bibliothèque cesse d'être vraie pour une autre, et pour
  celle-là dès qu'elle change de taille.

#### Le lot d'audit des vues de Nettoyage (2026-09-20)

- **La garde des doublons relit les données vivantes.** Les cochés sont
  réconciliés avec le groupe courant à chaque rendu : un refetch de scan
  pendant que la vue est montée ne verrouille plus des cases libres (cochés
  fantômes) et ne fait plus crasher le rendu quand le gardé a disparu — un
  `!` sur un `find` restait, et l'application n'a pas d'ErrorBoundary : le
  crash y est un écran blanc. Rien ne part en Revue sans gardé désigné.
- **La suppression INDIVIDUELLE d'une collection vide passe en Revue niveau
  2** (nouvelle op `delete-collections`) : le DELETE partait au clic, sans
  aucun garde — DOMAINE.md classe « supprimer des collections » parmi les
  irréversibles (frappe SUPPRIMER). Chaque id part par son DELETE ; une op
  de Revue inconnue ne retombe plus dans le cleanup global.
- **Un parent avec sous-collections n'est plus « vide »** : le `count` de
  Raindrop ne voit que les signets directs — la vue et le compteur du
  tableau de bord partagent désormais la même définition
  (`collectionsVides`), sinon deux chiffres pour une même action.
  L'échec de chargement se dit enfin (un « Chargement… » éternel avant),
  avec son Réessayer.
- **Non-taggés au patron « ligne activable »** : un arrêt de tabulation par
  LIGNE (un par case avant — des centaines), et la fiche ouvrable au
  clavier : le titre en est le bouton. Au passage `Ligne` reçoit les props
  de sa balise et n'« entre » plus depuis un contrôle interne — le click
  d'Entrée partait de la case au lieu du bouton visé.
- **« Remplacer par l'URL finale » tient à la pagination** : le succès
  remonte à la vue — la ligne remplacée ressuscitait à chaque retour sur sa
  page, avec son bouton.
- **`CleanupView` redescend à 289 lignes** (390, à dix du plafond) :
  `Doublons` vit dans `ResultatsDoublons`, ses tests avec lui — même
  frontière que `ResultatsLiens` avant elle.

### Pré-versions publiées

`v0.1.0-pre.1` (2026-09-17) à `v0.1.0-pre.20` (2026-09-22), macOS Apple
Silicon, signature ad-hoc. `pre.2` et `pre.3` ont vu leurs binaires
**remplacés** après publication, un défaut ayant été trouvé à l'usage dans
l'heure — les notes de chaque version le disent. `pre.13` embarquait un
correctif de sélection de drag **inopérant dans le vrai webview** :
`pre.14` (publiée le jour même) le remplace. Les dernières :
`pre.17` (2026-09-21) apporte la lecture et la page web, `pre.18` (le soir
même) corrige deux défauts remontés à l'usage de `pre.17` — drag de
fenêtre muet, images dupliquées —, `pre.19` et `pre.20` (2026-09-22)
l'inversion clic → lecture puis les vues sauvegardées.

### Problèmes connus

- Écriture des surlignages, agent IA, moteur de règles et packaging
  restent hors périmètre de la Phase 1 (spécification §12).
- **Une sauvegarde interrompue par l'arrêt de l'application recommence de
  zéro.** La coupure *réseau*, elle, est rattrapée depuis le 2026-09-19 (voir
  plus haut) ; c'est la reprise à travers un redémarrage du processus qui reste
  différée — un arbitrage, pas un oubli : reprendre à la page N suppose que la
  pagination n'ait pas bougé, or l'écart entre deux lancements n'est pas borné,
  et le gain se chiffre à 2 min 20 de travail de fond.
- **L'automatisme de sauvegarde des 24 h reste dormant** tant qu'aucune
  sauvegarde n'a été lancée à la main — conséquence assumée du choix
  « première sauvegarde explicite ».
- **L'analyse des liens n'a jamais été exécutée en grand.** Elle vérifierait
  11 968 adresses distinctes auprès d'autant de serveurs tiers ; seuls ses
  mécanismes sont éprouvés — dédoublonnage confirmé sur le sidecar réel,
  reprise après interruption couverte par trois tests. Sa durée réelle, son
  taux de liens indéterminés et sa tenue sur la longueur restent inconnus.
- Le budget d'archives de 5 Go tient **~1 600 archives** et non ~2 400 : il
  avait été calibré sur « 2,1 Mo pièce », la mesure réelle donne 3,18 Mo en
  moyenne. Le nombre est inchangé — c'est un budget, pas une prédiction — mais
  l'éviction qu'il provoque est désormais annoncée.
