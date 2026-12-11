# Backlog initial — Ramage

> Chaque ticket existe aussi en **issue GitHub** et sur le **kanban** du projet (onglet *Projects* du dépôt).
> Dans le code, `grep -rn "RAM-0XX" .` montre les endroits où intervenir.

| Niveau | Pour qui | Tickets |
|---|---|---|
| 🟢 Débutant | Premiers pas : une seule couche, peu de fichiers | RAM-001, RAM-002, RAM-003, RAM-004, RAM-005, RAM-010, RAM-012, RAM-015, RAM-027, RAM-033 |
| 🟡 Intermédiaire | Une fonctionnalité complète, souvent front + back | RAM-006, RAM-007, RAM-008, RAM-009, RAM-011, RAM-013, RAM-014, RAM-016, RAM-018, RAM-019, RAM-020, RAM-022, RAM-026, RAM-030, RAM-031, RAM-032, RAM-034, RAM-035, RAM-036 |
| 🔴 Avancé | Performance, sécurité, embarqué, IA | RAM-017, RAM-021, RAM-023, RAM-024, RAM-025, RAM-028, RAM-029 |

**Ordre conseillé :** RAM-005 → RAM-010 → RAM-006 → RAM-007 → RAM-013 → RAM-016 → RAM-023. Le reste peut se faire en parallèle.

### Dépendances principales

```
RAM-005 (NDSI) ──▶ RAM-010 (NDSI sur la courbe)
RAM-006 (fusion événements) ──▶ RAM-007 (cadres sur le spectrogramme) ──▶ RAM-029 (annotation)
RAM-013 (clés capteurs) ──▶ RAM-016 (nouveau capteur) ──▶ RAM-024 (firmware)
                      └──▶ RAM-014 (file d'attente du simulateur)
RAM-022 (CI multi-cibles) ──▶ RAM-021 (WebAssembly)
RAM-029 (annotation) ──▶ RAM-025 (reconnaissance d'espèces)
RAM-035 (tests d'intégration) ──▶ RAM-036 (déploiement)
```

---

## 🟢 Débutant

### [RAM-001] Créer une page 404 personnalisée

**Compétences :** `frontend`

**User Story**
> En tant que **visiteur**, je veux voir une page claire quand je me trompe d'URL, afin de retrouver facilement mon chemin.

**Critères d'acceptation**
- [ ] Étant donné une URL inexistante (ex. `/abc`), quand je l'ouvre, alors une page « Pas un bruit ici… 🤫 » s'affiche.
- [ ] La page contient un bouton vers la carte des capteurs.
- [ ] L'en-tête et le pied de page restent visibles.
- [ ] La page est lisible sur mobile (360 px).

**Fichiers concernés :** `frontend/src/pages/NotFoundPage.vue` (à créer), `frontend/src/router.ts`
**💡 Indices :** route `path: "/:pathMatch(.*)*"` de Vue Router ; maquette : [Maquettes §5](Maquettes).

---

### [RAM-002] Afficher « il y a 5 min » pour le dernier son d'un capteur

**Compétences :** `frontend`

**User Story**
> En tant que **naturaliste**, je veux savoir d'un coup d'œil depuis quand un capteur n'a rien envoyé, afin de repérer une panne.

**Critères d'acceptation**
- [ ] `timeAgo` renvoie « à l'instant » (< 1 min), « il y a 5 min », « il y a 3 h », « hier », « il y a 4 jours ».
- [ ] `timeAgo(null)` renvoie « jamais ».
- [ ] Le paramètre `now` est utilisé (testable sans dépendre de l'heure réelle).
- [ ] Les cartes de capteurs de l'accueil utilisent la fonction.

**Fichiers concernés :** `frontend/src/lib/format.ts`
**💡 Indices :** `Intl.RelativeTimeFormat("fr", { numeric: "auto" })` fait une partie du travail.

---

### [RAM-003] Colorer les capteurs sur la carte selon leur activité

**Compétences :** `frontend` `ux/ui`
**Spécifications :** F-01

**User Story**
> En tant que **chargée de mission environnement**, je veux voir sur la carte quels lieux sont les plus riches en sons, afin de comparer mes parcs d'un coup d'œil.

**Critères d'acceptation**
- [ ] Le point d'un capteur a 3 couleurs selon son ACI 24 h (seuils en constantes nommées, documentés dans le Cahier des charges).
- [ ] Un capteur sans enregistrement depuis 24 h (`aci24h` nul) est gris.
- [ ] Une légende sous la carte explique les 4 couleurs.
- [ ] Les couleurs restent distinguables pour un daltonien (vérifier avec un simulateur).

**Fichiers concernés :** `frontend/src/components/SensorMap.vue`
**💡 Indices :** les valeurs de démo vont d'environ 1 500 (jardin la nuit) à 2 000 (forêt à l'aube).

---

### [RAM-004] Lire les fichiers WAV 24 et 32 bits

**Compétences :** `backend` `traitement du signal`
**Spécifications :** R-05

**User Story**
> En tant que **naturaliste équipé d'un enregistreur du commerce**, je veux envoyer mes fichiers 24 bits, afin de ne pas avoir à les convertir.

**Critères d'acceptation**
- [ ] `wav::read` accepte le PCM entier 24 et 32 bits, et le flottant 32 bits (code de format 3).
- [ ] Les valeurs lues sont entre -1.0 et 1.0.
- [ ] Le test `reads_24_bit_pcm` n'est plus `#[ignore]` et passe ; ajouter un test pour le flottant.
- [ ] Les formats encore non pris en charge renvoient toujours `WavError::Unsupported`.

**Fichiers concernés :** `engine/src/wav.rs`
**💡 Indices :** un échantillon 24 bits = 3 octets little-endian signés ; `i32::from_le_bytes([0, b0, b1, b2]) >> 8` donne la valeur avec le bon signe.

---

### [RAM-005] Calculer le NDSI

**Compétences :** `traitement du signal` `data`
**Spécifications :** F-11, [Indices acoustiques](Indices-acoustiques#ndsi--normalized-difference-soundscape-index)

**User Story**
> En tant que **chargée de mission environnement**, je veux savoir si un lieu est dominé par les sons naturels ou par le bruit humain, afin de mesurer l'effet du trafic.

**Critères d'acceptation**
- [ ] `indices::ndsi` renvoie `(B − A) / (B + A)` avec `B` = énergie 2–8 kHz et `A` = énergie 1–2 kHz.
- [ ] Renvoie `None` sur un silence total.
- [ ] Le test `ndsi_is_positive_at_dawn_and_negative_by_the_road` n'est plus `#[ignore]` et passe.
- [ ] Les nouveaux enregistrements ont une colonne `ndsi` renseignée (vérifier dans Adminer après `docker compose down -v && docker compose up`).

**Fichiers concernés :** `engine/src/indices.rs`
**💡 Indices :** `band_power` existe déjà.

---

### [RAM-010] Ajouter le NDSI sur la courbe du capteur

**Compétences :** `frontend`
**Dépend de :** RAM-005 · **Spécifications :** F-03

**User Story**
> En tant que **naturaliste**, je veux voir l'ACI et le NDSI sur le même graphique, afin de comprendre si une baisse d'activité vient du bruit humain.

**Critères d'acceptation**
- [ ] La courbe du NDSI s'affiche avec son propre axe à droite, de -1 à 1.
- [ ] Une légende distingue les deux courbes (couleur **et** style de trait).
- [ ] Si tous les `ndsiAvg` sont nuls, la courbe NDSI n'apparaît pas.
- [ ] Les données factices (`mockData.ts`) contiennent un NDSI réaliste.

**Fichiers concernés :** `frontend/src/components/DailyChart.vue`, `frontend/src/lib/mockData.ts`

---

### [RAM-012] Choisir la période de la courbe (7, 14 ou 30 jours)

**Compétences :** `frontend`
**Spécifications :** F-03

**User Story**
> En tant que **chargée de mission environnement**, je veux changer la période affichée, afin de voir les tendances sur un mois.

**Critères d'acceptation**
- [ ] Trois boutons 7 j / 14 j / 30 j au-dessus de la courbe ; le bouton actif est mis en évidence.
- [ ] Changer de période recharge uniquement la courbe (pas la liste des enregistrements).
- [ ] La période choisie est dans l'URL (`?jours=30`) : un lien partagé garde la même vue.

**Fichiers concernés :** `frontend/src/pages/SensorPage.vue`
**💡 Indices :** `useRoute().query` et `router.replace` ; pensez à `SEED_DAYS=30` dans `.env` pour avoir des données.

---

### [RAM-015] Page « Comprendre les indices »

**Compétences :** `frontend` `documentation` `ux/ui`
**Spécifications :** F-08, R-03

**User Story**
> En tant que **professeure de SVT**, je veux une page qui explique simplement ce que mesure chaque indice, afin de l'utiliser en classe.

**Critères d'acceptation**
- [ ] Route `/indices`, lien dans l'en-tête.
- [ ] Une section par indice (ACI, NDSI, BI, événements) : une phrase simple, un schéma, la référence scientifique.
- [ ] Un texte compréhensible par un élève de 4e (faire relire par quelqu'un qui n'est pas développeur).
- [ ] Les valeurs affichées ailleurs (fiche capteur, enregistrement) renvoient vers la bonne section (ancre).

**Fichiers concernés :** `frontend/src/pages/IndicesPage.vue` (à créer), `frontend/src/router.ts`, `frontend/src/components/AppHeader.vue`
**💡 Indices :** contenu de départ : page [Indices acoustiques](Indices-acoustiques) ; maquette : [Maquettes §4](Maquettes).

---

### [RAM-027] Réaliser les maquettes graphiques

**Compétences :** `ux/ui`

**User Story**
> En tant qu'**équipe**, nous voulons des maquettes graphiques des 5 écrans, afin que le frontend ait une direction visuelle commune.

**Critères d'acceptation**
- [ ] Maquettes desktop **et** mobile des écrans décrits dans [Maquettes](Maquettes) (accueil, capteur, enregistrement, indices, 404).
- [ ] Une petite charte : couleurs, typographies, états (survol, sélection, vide, chargement, erreur).
- [ ] Contrastes conformes WCAG AA.
- [ ] Les images sont ajoutées à la page [Maquettes](Maquettes) du wiki ; les retours de l'équipe sont recueillis dans Discussions.

**Fichiers concernés :** wiki uniquement
**💡 Indices :** Figma, Penpot (open source) ou Excalidraw.

---

### [RAM-033] Audit d'accessibilité de l'interface

**Compétences :** `ux/ui` `tests & qualité`

**User Story**
> En tant que **visiteur utilisant un lecteur d'écran**, je veux pouvoir consulter les capteurs et leurs indices, afin d'accéder aux mêmes informations que les autres.

**Critères d'acceptation**
- [ ] Rapport d'audit (Lighthouse + axe DevTools + test au clavier) publié dans une page du wiki.
- [ ] Les capteurs sont accessibles au clavier et au lecteur d'écran sans passer par la carte (liste équivalente).
- [ ] Le graphique et le spectrogramme ont une alternative textuelle utile (valeurs principales).
- [ ] Les problèmes restants font l'objet de nouvelles issues.

**Fichiers concernés :** `frontend/src/**`

---

## 🟡 Intermédiaire

### [RAM-006] Regrouper les syllabes d'un même chant

**Compétences :** `traitement du signal`
**Spécifications :** F-06, [Indices acoustiques](Indices-acoustiques#détection-dévénements)

**User Story**
> En tant que **naturaliste**, je veux qu'un chant de plusieurs notes compte pour un seul événement, afin que le nombre d'événements reflète le nombre de chants.

**Critères d'acceptation**
- [ ] Deux événements séparés de moins de `max_gap_s` sont fusionnés (début du premier, fin du second, pic le plus fort).
- [ ] Les événements plus courts que `min_duration_s` sont supprimés.
- [ ] Le test `merges_syllables_of_the_same_song` est écrit, n'est plus `#[ignore]` et passe.
- [ ] Sur `Scene::dawn_chorus`, le nombre d'événements est proche du nombre de chants générés (± 30 %) : ajouter ce test.

**Fichiers concernés :** `engine/src/events.rs`
**💡 Indices :** `synth::generate` sait combien de chants il a placés : vous pouvez exposer ce nombre pour le test.

---

### [RAM-007] Encadrer les événements sur le spectrogramme

**Compétences :** `frontend` `ux/ui`
**Dépend de :** RAM-006 (recommandé) · **Spécifications :** F-06

**User Story**
> En tant que **naturaliste**, je veux voir où sont les chants détectés sur l'image, afin de vérifier la détection et d'écouter le bon passage.

**Critères d'acceptation**
- [ ] Chaque événement est encadré sur le spectrogramme (position horizontale = temps, verticale = fréquence du pic ± 500 Hz).
- [ ] Survoler une ligne du tableau surligne le cadre, et inversement.
- [ ] Cliquer sur un événement positionne le lecteur audio à son début.

**Fichiers concernés :** `frontend/src/components/SpectrogramView.vue`, `frontend/src/pages/RecordingPage.vue`

---

### [RAM-008] Profil horaire : à quelle heure chante ce lieu ?

**Compétences :** `backend` `base de données` `frontend` `data`
**Spécifications :** F-07, R-04

**User Story**
> En tant que **naturaliste**, je veux voir l'activité moyenne heure par heure, afin de savoir quand poser mon micro ou venir observer.

**Critères d'acceptation**
- [ ] `GET /api/sensors/:id/hourly?days=30` renvoie 24 valeurs (heure de Paris 0 → 23) : ACI moyen, nombre moyen d'événements, nombre d'enregistrements.
- [ ] Les heures sans données sont présentes avec des valeurs nulles.
- [ ] La fiche capteur affiche un histogramme en barres (SVG, comme `DailyChart`).
- [ ] Sur les données de démo, le pic de la forêt est entre 5 h et 8 h.
- [ ] La route est documentée dans la page [Architecture](Architecture).

**Fichiers concernés :** `api/src/routes/mod.rs`, `api/src/routes/sensors.rs`, `api/src/models.rs`, `frontend/src/components/HourlyChart.vue` (à créer)
**💡 Indices :** `extract(hour FROM recorded_at AT TIME ZONE 'Europe/Paris')` et `generate_series(0, 23)`.

---

### [RAM-009] Pagination des enregistrements

**Compétences :** `backend` `frontend`
**Spécifications :** F-04

**User Story**
> En tant que **chargée de mission environnement**, je veux remonter dans l'historique d'un capteur, afin de retrouver un enregistrement précis.

**Critères d'acceptation**
- [ ] `GET /api/recordings?sensor_id=1&before=<date ISO>&limit=20` renvoie les 20 enregistrements antérieurs à la date (pagination par curseur, pas par `OFFSET`).
- [ ] Filtres optionnels `from` / `to`.
- [ ] Bouton « Plus anciens » sous le tableau ; il disparaît quand il n'y a plus rien.
- [ ] Un test vérifie qu'aucun enregistrement n'est sauté ni dupliqué entre deux pages.

**Fichiers concernés :** `api/src/routes/recordings.rs`, `frontend/src/pages/SensorPage.vue`, `frontend/src/lib/api.ts`

---

### [RAM-011] Calculer le Bioacoustic Index

**Compétences :** `traitement du signal` `data`
**Spécifications :** F-11, [Indices acoustiques](Indices-acoustiques#bi--bioacoustic-index)

**User Story**
> En tant que **naturaliste**, je veux un indice qui augmente avec l'abondance des chants, afin de comparer deux matinées.

**Critères d'acceptation**
- [ ] `indices::bioacoustic_index` suit la méthode décrite dans le wiki (spectre moyen en dB, 2–8 kHz, aire au-dessus du minimum).
- [ ] Le test `bioacoustic_index_grows_with_bird_activity` n'est plus `#[ignore]` et passe.
- [ ] Le BI est affiché sur la page d'un enregistrement.
- [ ] Doctest avec un exemple chiffré.

**Fichiers concernés :** `engine/src/indices.rs`, `frontend/src/pages/RecordingPage.vue`

---

### [RAM-013] Authentifier les capteurs par clé d'API

**Compétences :** `backend` `cybersécurité` `base de données`
**Spécifications :** F-10

**User Story**
> En tant que **responsable du service**, je veux que seuls les capteurs enregistrés puissent envoyer des sons, afin d'éviter les données falsifiées.

**Critères d'acceptation**
- [ ] Nouvelle migration : colonne `api_key_hash` sur `sensors` (jamais la clé en clair).
- [ ] `POST /api/recordings` exige l'en-tête `X-Sensor-Key` ; 401 si absent ou faux, sans dire lequel des deux.
- [ ] La comparaison est en temps constant.
- [ ] Le seed génère une clé par capteur de démo et l'affiche une seule fois dans les journaux ; le simulateur lit ses clés dans `RAMAGE_SENSOR_KEYS`.
- [ ] Documenter dans la page [Architecture](Architecture).

**Fichiers concernés :** `api/migrations/`, `api/src/routes/recordings.rs`, `api/src/seed.rs`, `sensor-sim/src/main.rs`
**💡 Indices :** hachage SHA-256 d'une clé aléatoire de 32 octets suffit ici (ce n'est pas un mot de passe humain) ; crates `sha2`, `subtle`, `rand`.

---

### [RAM-014] File d'attente hors ligne du simulateur

**Compétences :** `backend` `embarqué`
**Dépend de :** RAM-013 (recommandé)

**User Story**
> En tant que **capteur posé en forêt**, je veux garder mes enregistrements quand le réseau tombe, afin de ne perdre aucune donnée.

**Critères d'acceptation**
- [ ] Un envoi échoué est écrit dans un dossier `queue/` (WAV + date d'enregistrement d'origine).
- [ ] Au cycle suivant, la file est vidée dans l'ordre chronologique avant le nouvel enregistrement.
- [ ] Taille maximale de la file configurable ; au-delà, les plus anciens sont supprimés (et un message l'indique).
- [ ] Test : API arrêtée pendant 3 cycles puis relancée ⇒ les 3 enregistrements arrivent avec leur date d'origine.

**Fichiers concernés :** `sensor-sim/src/main.rs`
**💡 Indices :** cette logique sera reprise dans le firmware (RAM-024) : gardez-la dans un module séparé et sans dépendance.

---

### [RAM-016] Enregistrer un nouveau capteur

**Compétences :** `backend` `frontend`
**Dépend de :** RAM-013 · **Spécifications :** F-14

**User Story**
> En tant que **naturaliste**, je veux déclarer mon capteur en le plaçant sur la carte, afin qu'il commence à envoyer ses sons.

**Critères d'acceptation**
- [ ] `POST /api/sensors` (nom, habitat, latitude, longitude) crée le capteur et renvoie sa clé d'API **une seule fois**.
- [ ] Validation : nom non vide, habitat connu, coordonnées en France métropolitaine ; erreurs 400 explicites.
- [ ] Page `/capteurs/nouveau` : formulaire + clic sur la carte pour placer le point.
- [ ] La clé affichée a un bouton « Copier » et un avertissement « elle ne sera plus jamais affichée ».

**Fichiers concernés :** `api/src/routes/sensors.rs`, `frontend/src/pages/NewSensorPage.vue` (à créer)

---

### [RAM-018] Curseur de lecture sur le spectrogramme

**Compétences :** `frontend`
**Spécifications :** F-05

**User Story**
> En tant qu'**élève**, je veux voir sur l'image ce que j'entends, afin de faire le lien entre un son et sa forme.

**Critères d'acceptation**
- [ ] Une ligne verticale avance sur le spectrogramme pendant la lecture.
- [ ] Cliquer sur le spectrogramme positionne la lecture à cet instant.
- [ ] Le curseur reste fluide (`requestAnimationFrame`, pas de redessin complet du canvas).

**Fichiers concernés :** `frontend/src/components/SpectrogramView.vue`, `frontend/src/pages/RecordingPage.vue`

---

### [RAM-019] Mettre en cache les spectrogrammes

**Compétences :** `backend`

**User Story**
> En tant que **visiteur**, je veux que la page d'un enregistrement s'affiche vite, afin de ne pas attendre à chaque visite.

**Critères d'acceptation**
- [ ] L'image calculée est conservée (disque à côté du WAV, ou mémoire avec taille maximale) pour chaque couple (largeur, hauteur).
- [ ] En-têtes HTTP `Cache-Control` et `ETag` : un second chargement renvoie 304.
- [ ] Mesure avant / après documentée dans la PR (temps de réponse moyen sur 20 appels).

**Fichiers concernés :** `api/src/routes/recordings.rs`, `api/src/storage.rs`

---

### [RAM-020] Exporter les données ouvertes

**Compétences :** `api & intégration` `data`
**Spécifications :** F-09, R-06

**User Story**
> En tant que **chercheur**, je veux télécharger les indices de tous les capteurs, afin de les analyser avec mes propres outils.

**Critères d'acceptation**
- [ ] `GET /api/export/indices.csv?from=&to=` : une ligne par enregistrement (capteur, habitat, coordonnées, date UTC, ACI, NDSI, BI, événements) — jamais de son brut.
- [ ] Réponse en flux (*streaming*) : pas de chargement de toute la table en mémoire.
- [ ] Fichier `LICENCE-DONNEES.md` (Licence Ouverte Etalab 2.0) et lien de téléchargement dans le pied de page.
- [ ] Schéma des colonnes documenté dans le wiki.

**Fichiers concernés :** `api/src/routes/` (nouveau module `export.rs`), `frontend/src/App.vue`

---

### [RAM-022] Compiler le moteur pour WebAssembly et microcontrôleur en CI

**Compétences :** `devops`
**Spécifications :** R-01

**User Story**
> En tant que **mainteneur**, je veux que la CI vérifie que le moteur compile pour toutes ses cibles, afin qu'aucune PR ne casse sa portabilité.

**Critères d'acceptation**
- [ ] Job CI qui compile `ramage-engine` pour `wasm32-unknown-unknown`.
- [ ] Job CI qui compile le moteur en `no_std` (+ `alloc`) pour `thumbv6m-none-eabi` (RP2040) — rendre le moteur compatible `no_std` derrière une *feature* `std` activée par défaut.
- [ ] Un test CI échoue si une dépendance est ajoutée à `engine/Cargo.toml`.

**Fichiers concernés :** `.github/workflows/ci.yml`, `engine/Cargo.toml`, `engine/src/*.rs`
**💡 Indices :** en `no_std`, `f32::sin` n'existe pas : la crate `libm`… est une dépendance. À discuter dans Discussions (exception à R-01 ?).

---

### [RAM-026] Stocker les sons sur un stockage objet (S3)

**Compétences :** `cloud` `devops` `backend`

**User Story**
> En tant qu'**hébergeur**, je veux ranger les fichiers audio dans un stockage objet, afin de ne pas dépendre du disque du serveur.

**Critères d'acceptation**
- [ ] `STORAGE_BACKEND=fs|s3` ; en `s3`, les fichiers vont dans un bucket compatible S3.
- [ ] Service MinIO ajouté à `docker-compose.yml` (profil `s3`).
- [ ] Les routes audio et spectrogramme fonctionnent avec les deux modes.
- [ ] Une règle de cycle de vie supprime les sons de plus de 24 h (règle R-02).

**Fichiers concernés :** `api/src/storage.rs`, `api/src/config.rs`, `docker-compose.yml`

---

### [RAM-030] Alerter quand un capteur se tait

**Compétences :** `backend`
**Spécifications :** F-15

**User Story**
> En tant que **naturaliste**, je veux être prévenu quand mon capteur n'envoie plus rien, afin de changer sa batterie.

**Critères d'acceptation**
- [ ] Tâche périodique dans l'API (toutes les 15 min) qui repère les capteurs silencieux depuis plus de 3 h.
- [ ] Une alerte n'est émise qu'une fois par période de silence.
- [ ] Notification par webhook configurable (`ALERT_WEBHOOK_URL`), format JSON documenté.
- [ ] Badge « silencieux » sur la carte et la fiche capteur.

**Fichiers concernés :** `api/src/` (nouveau module `alerts.rs`), `api/migrations/`, `frontend/src/components/SensorMap.vue`

---

### [RAM-031] Observabilité de l'API

**Compétences :** `devops` `backend`

**User Story**
> En tant que **mainteneur**, je veux suivre le temps d'analyse et le nombre d'enregistrements reçus, afin de détecter les ralentissements.

**Critères d'acceptation**
- [ ] Route `/metrics` au format Prometheus : requêtes par route et code, durée d'analyse (histogramme), enregistrements reçus par capteur.
- [ ] Services Prometheus et Grafana dans un profil `monitoring` de `docker-compose.yml`, avec un tableau de bord fourni.
- [ ] Journaux structurés en JSON quand `LOG_FORMAT=json`.

**Fichiers concernés :** `api/src/main.rs`, `docker-compose.yml`, `monitoring/` (à créer)

---

### [RAM-032] Comparer deux périodes

**Compétences :** `data` `frontend` `backend`

**User Story**
> En tant que **chargée de mission environnement**, je veux comparer le paysage sonore d'un parc avant et après la fauche tardive, afin de mesurer l'effet de ma décision.

**Critères d'acceptation**
- [ ] Sur la fiche capteur, choix de deux périodes ; affichage côte à côte des moyennes (ACI, NDSI, événements) et de l'écart en %.
- [ ] Les profils horaires des deux périodes sont superposés.
- [ ] Mention de prudence si une période a moins de 50 enregistrements.

**Fichiers concernés :** `api/src/routes/sensors.rs`, `frontend/src/pages/SensorPage.vue`

---

### [RAM-034] Valider nos indices contre les implémentations de référence

**Compétences :** `data` `traitement du signal` `tests & qualité`

**User Story**
> En tant que **chercheur**, je veux être sûr que les indices de Ramage sont comparables à ceux de la littérature, afin de pouvoir les citer.

**Critères d'acceptation**
- [ ] Script (Python, dans `tools/validation/`) qui calcule ACI, NDSI et BI avec `scikit-maad` sur 10 sons de synthèse générés par `ramage-sensor-sim --out`.
- [ ] Comparaison avec Ramage : écarts documentés dans une page du wiki, avec l'explication des différences de réglages.
- [ ] Si un écart vient d'une erreur chez nous : issue créée.

**Fichiers concernés :** `tools/validation/` (à créer)

---

### [RAM-035] Tests d'intégration de l'API

**Compétences :** `tests & qualité` `backend`

**User Story**
> En tant que **contributeur**, je veux des tests qui appellent vraiment l'API avec une base, afin de modifier les routes sans peur.

**Critères d'acceptation**
- [ ] Tests avec `#[sqlx::test]` (base créée et migrée pour chaque test) dans `api/tests/`.
- [ ] Couvre : création d'un enregistrement (WAV de synthèse), lecture, 404, 400 sur un fichier non WAV, agrégat journalier.
- [ ] Service PostgreSQL ajouté au job Rust de la CI.

**Fichiers concernés :** `api/tests/` (à créer), `.github/workflows/ci.yml`
**💡 Indices :** séparer la construction du `Router` de `main` (fonction `app(state)`) pour pouvoir l'appeler dans les tests.

---

### [RAM-036] Déploiement d'une instance de démonstration

**Compétences :** `devops` `cloud`
**Dépend de :** RAM-035

**User Story**
> En tant qu'**équipe**, nous voulons une instance en ligne alimentée par le simulateur, afin de montrer Ramage sans rien installer.

**Critères d'acceptation**
- [ ] Image Docker de production multi-étapes (binaire Rust optimisé, image finale < 100 Mo).
- [ ] Frontend construit et servi en statique (même image ou image Nginx).
- [ ] `docker-compose.prod.yml` + documentation de déploiement dans le wiki (variables, sauvegarde de la base, mise à jour).
- [ ] Déploiement automatique depuis `main` (GitHub Actions) vers l'hébergeur choisi en Discussions.

**Fichiers concernés :** `api/Dockerfile.prod`, `frontend/Dockerfile.prod`, `docker-compose.prod.yml`, `.github/workflows/`

---

## 🔴 Avancé

### [RAM-017] Recherche spatiale des capteurs (PostGIS)

**Compétences :** `base de données` `backend` `architecture`
**Spécifications :** F-01

**User Story**
> En tant que **visiteur**, je veux que la carte reste rapide avec des milliers de capteurs, afin de naviguer dans toute la France.

**Critères d'acceptation**
- [ ] Passage à l'image `postgis/postgis:16-3.4`, migration : colonne `geom geography(Point, 4326)` + index GiST, remplie depuis latitude / longitude.
- [ ] `GET /api/sensors?bbox=ouest,sud,est,nord` ne renvoie que les capteurs visibles.
- [ ] Le frontend recharge les capteurs au déplacement de la carte (avec anti-rebond).
- [ ] Au-delà de 500 capteurs dans la zone : regroupement (*clustering*) côté carte.
- [ ] Benchmark avec 50 000 capteurs générés : < 50 ms par requête.

**Fichiers concernés :** `docker-compose.yml`, `api/migrations/`, `api/src/routes/sensors.rs`, `frontend/src/components/SensorMap.vue`

---

### [RAM-021] Analyser un son dans le navigateur (WebAssembly)

**Compétences :** `frontend` `architecture` `traitement du signal`
**Dépend de :** RAM-022

**User Story**
> En tant que **naturaliste**, je veux glisser un fichier WAV dans la page et voir aussitôt son spectrogramme et ses indices, sans l'envoyer à un serveur.

**Critères d'acceptation**
- [ ] Nouvelle crate `engine-wasm` (wasm-bindgen) qui expose `analyze(bytes)` et `spectrogram(bytes, width, height)`.
- [ ] Page `/analyser` : glisser-déposer un fichier, affichage du spectrogramme et des indices.
- [ ] Le calcul tourne dans un Web Worker (l'interface ne gèle pas).
- [ ] Les résultats sont identiques à ceux de l'API pour un même fichier (test).
- [ ] Le build WebAssembly est intégré au build du frontend et à la CI.

**Fichiers concernés :** `engine-wasm/` (à créer), `frontend/src/pages/AnalyzePage.vue` (à créer)

---

### [RAM-023] Écarter les enregistrements contenant des voix humaines

**Compétences :** `traitement du signal` `ia` `cybersécurité`
**Spécifications :** R-02

**User Story**
> En tant que **passant** près d'un capteur, je veux que ma conversation ne soit jamais conservée, afin que ma vie privée soit respectée.

**Critères d'acceptation**
- [ ] Le moteur détecte la présence probable de parole (énergie 300–3 400 Hz, modulation syllabique autour de 4 Hz, ou petit modèle — à argumenter dans Discussions).
- [ ] Si de la parole est détectée : les indices sont gardés, le fichier audio est **supprimé** et l'enregistrement est marqué `speech_detected`.
- [ ] Le générateur de synthèse sait produire une « voix » simplifiée pour les tests.
- [ ] Taux de faux négatifs mesuré sur un jeu de test documenté ; la règle R-02 du cahier des charges est mise à jour.

**Fichiers concernés :** `engine/src/` (nouveau module `speech.rs`), `engine/src/synth.rs`, `api/src/routes/recordings.rs`, `api/migrations/`

---

### [RAM-024] Firmware d'un enregistreur réel

**Compétences :** `embarqué`
**Dépend de :** RAM-013, RAM-022

**User Story**
> En tant que **naturaliste**, je veux un enregistreur à moins de 40 € qui fonctionne des semaines sur batterie, afin de poser des capteurs partout.

**Critères d'acceptation**
- [ ] Firmware Rust (`embassy`) pour ESP32-S3 ou RP2040 W + micro I2S (INMP441), dans `firmware/`.
- [ ] Toutes les N minutes : 30 s d'enregistrement à 16 kHz, envoi en Wi-Fi à l'API avec la clé du capteur.
- [ ] Veille profonde entre deux enregistrements ; consommation mesurée et documentée.
- [ ] Reprise de la file d'attente hors ligne (logique de RAM-014).
- [ ] Liste du matériel, schéma de câblage et guide de flashage dans le wiki.

**Fichiers concernés :** `firmware/` (à créer)
**💡 Indices :** `esp-hal` + `embassy-executor` ; commencez par faire clignoter une LED, puis lire l'I2S.

---

### [RAM-025] Reconnaître les espèces d'oiseaux

**Compétences :** `ia` `data` `backend`
**Dépend de :** RAM-029 (pour le jeu de validation)

**User Story**
> En tant que **naturaliste**, je veux savoir quelles espèces ont probablement chanté, afin de suivre leur présence au fil des saisons.

**Critères d'acceptation**
- [ ] Choix argumenté d'un modèle pré-entraîné **à licence compatible** (vérifier la licence des poids) ou entraînement d'un petit modèle sur des données ouvertes (xeno-canto, en respectant leurs licences).
- [ ] Inférence en Rust (`ort` / ONNX Runtime ou `tract`) dans un module séparé du moteur (le moteur reste sans dépendance, R-01).
- [ ] Table `detections` (enregistrement, espèce, score, début, fin) ; seuil de confiance configurable.
- [ ] Affichage des espèces probables sur la page d'un enregistrement, avec le score et un avertissement « détection automatique ».
- [ ] Précision mesurée sur le jeu annoté (RAM-029) et publiée dans le wiki.

**Fichiers concernés :** `species/` (à créer), `api/`, `frontend/src/pages/RecordingPage.vue`

---

### [RAM-028] Enregistrer depuis son téléphone (application web installable)

**Compétences :** `mobile` `frontend`
**Dépend de :** RAM-016

**User Story**
> En tant que **naturaliste en balade**, je veux enregistrer 30 secondes avec mon téléphone et les envoyer, afin de contribuer sans matériel.

**Critères d'acceptation**
- [ ] Application web installable (PWA : manifeste, service worker, icônes).
- [ ] Enregistrement 30 s via le micro (`getUserMedia` + `AudioWorklet`), rééchantillonné à 16 kHz mono, encodé en WAV.
- [ ] Position GPS jointe, avec l'accord explicite de l'utilisateur.
- [ ] Hors connexion : l'enregistrement attend et part au retour du réseau.
- [ ] Testé sur Android (Chrome) et iOS (Safari).

**Fichiers concernés :** `frontend/` (manifeste, service worker, page `/enregistrer`), `api/` (capteurs « mobiles »)

---

### [RAM-029] Interface d'annotation des sons

**Compétences :** `frontend` `data`
**Dépend de :** RAM-007

**User Story**
> En tant que **naturaliste expert**, je veux étiqueter les chants d'un enregistrement avec le nom de l'espèce, afin de constituer un jeu de données de référence.

**Critères d'acceptation**
- [ ] Sur le spectrogramme, dessiner un rectangle (temps × fréquence) et choisir une espèce dans une liste avec recherche.
- [ ] Les annotations sont enregistrées en base (nouvelle table + routes) et modifiables.
- [ ] Les sons annotés ne sont **pas** supprimés au bout de 24 h (exception à documenter dans R-02, uniquement sans voix humaine : RAM-023).
- [ ] Export du jeu annoté dans un format standard (Raven selection table ou CSV documenté).

**Fichiers concernés :** `frontend/src/components/SpectrogramView.vue`, `api/migrations/`, `api/src/routes/` (nouveau module `annotations.rs`)
