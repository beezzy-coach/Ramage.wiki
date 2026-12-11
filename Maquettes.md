# Maquettes

> Les maquettes graphiques sont **à réaliser par l'équipe** (ticket RAM-027). Cette page décrit le contenu et le comportement attendus de chaque écran ; elle sert de point de départ.

## 1. Accueil — carte des capteurs (`/`)

```
┌──────────────────────────────────────────────────────────┐
│ 🐦 Ramage                       Carte des capteurs │ Indices │
├──────────────────────────────────────────────────────────┤
│ Écouter la nature, capteur par capteur                   │
│ [texte d'introduction, 2 lignes]                         │
│ ┌──────────────────────────────────────────────────────┐ │
│ │                 carte (MapLibre)                     │ │
│ │      ●  ●            ●                               │ │
│ │                 ●         ●                          │ │
│ └──────────────────────────────────────────────────────┘ │
│ Légende : ● riche ● moyen ● pauvre ● silencieux (RAM-003)│
│ Capteurs                                                 │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│ │ Bois de la… │ │ Parc des…   │ │ Jardin…     │          │
│ │ [Forêt]     │ │ [Parc]      │ │ [Jardin]    │          │
│ │ ACI 24h 1890│ │ ACI 24h 1610│ │ ACI 24h —   │          │
│ │ il y a 5 min│ │ il y a 1 h  │ │ il y a 2 j  │          │
│ └─────────────┘ └─────────────┘ └─────────────┘          │
└──────────────────────────────────────────────────────────┘
```

- Clic sur un point de la carte ou sur une carte → fiche capteur.
- Couleur du point : ACI 24 h (RAM-003) ; gris si aucun son depuis 24 h.

## 2. Fiche capteur (`/capteurs/:id`)

```
← Tous les capteurs
Bois de la Ramée                        [Forêt]
┌ Complexité acoustique ─────────── [7 j | 14 j | 30 j] (RAM-012)
│  courbe ACI par jour  (+ NDSI axe de droite, RAM-010)
└────────────────────────────────────────────────
┌ À quelle heure chante ce lieu ? (RAM-008) ─────
│  barres : ACI moyen par heure, 0 h → 23 h
└────────────────────────────────────────────────
┌ Derniers enregistrements ──────────────────────
│ Date          ACI    Événements
│ 11 déc. 06:30 1 932  27        Écouter
│ 11 déc. 04:30 1 610   3        Écouter
│ …                              [Plus ancien] (RAM-009)
└────────────────────────────────────────────────
```

## 3. Enregistrement (`/enregistrements/:id`)

```
← Retour au capteur
Enregistrement du 11 déc., 06:30
┌──────────────────────────────────────────────┐ 8 kHz
│ spectrogramme   ▭  ▭      ▭  (cadres : RAM-007)
│                 │ curseur de lecture (RAM-018)
└──────────────────────────────────────────────┘ 0 Hz
[▶ lecteur audio ───────────────── 0:12 / 0:30]
┌ ACI ┐ ┌ NDSI ┐ ┌ Événements ┐
│1 932│ │ 0,74 │ │    27      │
└─────┘ └──────┘ └────────────┘
Événements sonores
Début   Durée   Fréquence dominante   (survol ⇒ surligné sur l'image)
```

## 4. Comprendre les indices (`/indices`) — RAM-015

Une section par indice (ACI, NDSI, BI, événements) : une phrase simple, un schéma, un exemple sonore « riche » et un « pauvre » à écouter, et le lien vers la publication scientifique. Public visé : collégiens (persona Mme Laurent).

## 5. Page 404 — RAM-001

« Pas un bruit ici… 🤫 » avec un bouton vers la carte des capteurs.

## Arbre de composants

```
App
├── AppHeader
└── RouterView
    ├── HomePage ── SensorMap, MockDataNotice
    ├── SensorPage ── DailyChart, MockDataNotice
    └── RecordingPage ── SpectrogramView, MockDataNotice
```

## Charte

- Couleur principale : vert `#2e7d32` ; fond clair `#fafbf8`.
- Spectrogramme : palette « nuit → feuillage » (sombre = silence, vert clair = son fort).
- Interface entièrement en français, nombres au format français (virgule décimale).
