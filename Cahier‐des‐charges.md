# Cahier des charges fonctionnel — Ramage

## 1. Contexte

On mesure la biodiversité en comptant les espèces : c'est précis, mais long, coûteux, et réservé aux spécialistes. Or un milieu riche en vie **s'entend** : chants d'oiseaux, stridulations d'insectes, cris de chauves-souris. Depuis une quinzaine d'années, l'**écoacoustique** propose des indices calculés directement sur le son (complexité acoustique, part des sons naturels face au bruit humain…) qui suivent l'état d'un milieu jour après jour, sans intervention humaine.

Ramage rend cette approche accessible : un enregistreur à quelques dizaines d'euros, un logiciel ouvert qui analyse les sons, et une carte publique qui montre comment le paysage sonore évolue au fil des heures et des saisons.

### Objectifs

- **Recevoir** des enregistrements courts (30 s) envoyés régulièrement par des capteurs.
- **Analyser** chaque enregistrement : indices acoustiques, événements sonores, puis (à terme) espèces probables.
- **Restituer** les résultats sur une carte, par capteur, par jour et par heure, avec l'explication de chaque indice.
- **Ouvrir** les données (indices agrégés) sous licence libre.

## 2. Personas

| Persona | Profil | Besoin principal |
|---|---|---|
| **Inès, 52 ans, chargée de mission environnement d'une commune** | Gère les espaces verts, veut évaluer l'effet d'une gestion différenciée (fauche tardive) | Comparer le paysage sonore d'un parc avant / après, sur plusieurs mois |
| **Hugo, 29 ans, naturaliste amateur** | Fait des sorties ornithologiques, a posé un capteur dans son jardin | Écouter les sons de l'aube et savoir quelles espèces sont passées |
| **Mme Laurent, professeure de SVT** | Projet de classe sur la biodiversité du quartier | Une carte simple et des explications compréhensibles par des collégiens |
| **Contributeur** | Développeur, du débutant au confirmé | Un ticket clair, un environnement qui démarre en une commande, une revue de code bienveillante |

## 3. Périmètre

### Inclus dans le MVP

- Réception d'enregistrements WAV par l'API, analyse et stockage (F-10, F-11).
- Indices ACI, NDSI et BI ; détection d'événements dans la bande 2–8 kHz.
- Carte des capteurs, fiche capteur avec courbe journalière, liste des enregistrements (F-01 à F-04).
- Page d'un enregistrement : écoute, spectrogramme, événements (F-05, F-06).
- Données de démo et simulateur de capteurs (F-12, F-13).
- Authentification des capteurs par clé d'API (RAM-013).

### Hors MVP (évolutions)

- Firmware d'un enregistreur réel (RAM-024).
- Reconnaissance automatique des espèces (RAM-025).
- Analyse dans le navigateur grâce à WebAssembly (RAM-021).
- Application mobile de terrain (RAM-028).
- Comptes utilisateurs et gestion fine des droits.

## 4. Fonctionnalités

| Réf. | Fonctionnalité | État |
|---|---|---|
| F-01 | Carte des capteurs | ✅ (couleurs : RAM-003) |
| F-02 | Fiche capteur | ✅ |
| F-03 | Courbe journalière des indices | ✅ ACI · NDSI : RAM-010 · période : RAM-012 |
| F-04 | Liste des enregistrements | ✅ (pagination : RAM-009) |
| F-05 | Écoute et spectrogramme | ✅ (curseur : RAM-018) |
| F-06 | Événements sonores | ✅ détection simple (fusion : RAM-006, affichage : RAM-007) |
| F-07 | Profil horaire (« à quelle heure chante ce lieu ? ») | RAM-008 |
| F-08 | Page « Comprendre les indices » | RAM-015 |
| F-09 | Export des données ouvertes | RAM-020 |
| F-10 | Réception d'un enregistrement (`POST /api/recordings`) | ✅ (clé capteur : RAM-013) |
| F-11 | Analyse (moteur Rust) | ✅ ACI · NDSI : RAM-005 · BI : RAM-011 |
| F-12 | Données de démo | ✅ |
| F-13 | Simulateur de capteurs | ✅ (file d'attente hors ligne : RAM-014) |
| F-14 | Enregistrement d'un nouveau capteur | RAM-016 |
| F-15 | Alerte capteur silencieux | RAM-030 |

## 5. Règles métier

| Réf. | Règle |
|---|---|
| **R-01** | Le moteur d'analyse (`engine/`) **n'a aucune dépendance externe**. Il doit pouvoir être compilé pour le serveur, pour le navigateur (WebAssembly) et pour un microcontrôleur. |
| **R-02** | **Vie privée** : un enregistrement peut capter des voix. Aucun son contenant une voix humaine intelligible ne doit être conservé ni publié (filtrage : RAM-023). En attendant, seuls les sons des dernières 24 heures sont conservés, et uniquement pour des capteurs installés avec l'accord du propriétaire du lieu. |
| **R-03** | **Pas de boîte noire** : chaque indice affiché renvoie vers sa formule et sa référence scientifique (page [Indices acoustiques](Indices-acoustiques)). |
| **R-04** | Les dates sont stockées en **UTC** et affichées à l'heure de **Paris**. Un « jour » est un jour calendaire à Paris. |
| **R-05** | Un enregistrement dure **30 secondes**, échantillonné à **16 kHz**, mono, PCM 16 bits. D'autres formats peuvent être acceptés en entrée (RAM-004) mais sont convertis. |
| **R-06** | Les données exportées (indices agrégés, jamais les sons bruts) sont publiées sous **Licence Ouverte Etalab 2.0**. |

## 6. Glossaire

| Terme | Définition |
|---|---|
| **Paysage sonore** | L'ensemble des sons d'un lieu à un moment donné. |
| **Biophonie** | Sons produits par les êtres vivants non humains (oiseaux, insectes, amphibiens). |
| **Anthropophonie** | Sons d'origine humaine : trafic, machines, voix. |
| **Géophonie** | Sons naturels non biologiques : vent, pluie, rivière. |
| **Spectrogramme** | Image du son : le temps en abscisse, la fréquence en ordonnée, l'intensité en couleur. |
| **ACI, NDSI, BI** | Indices acoustiques, voir [Indices acoustiques](Indices-acoustiques). |
| **Événement sonore** | Portion de l'enregistrement où l'énergie dans la bande des chants dépasse nettement le bruit de fond. |
| **Chœur de l'aube** | Pic d'activité vocale des oiseaux autour du lever du soleil. |
