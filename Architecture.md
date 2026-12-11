# Architecture technique — Ramage

## Vue d'ensemble

```
 capteur (simulé ou réel)            navigateur
        │ POST WAV                        ▲  JSON
        ▼                                 │
 ┌──────────────── API Rust (Axum) ────────────────┐
 │ routes/ ──▶ moteur ramage-engine (analyse)      │
 │    │                                            │
 │    ├──▶ PostgreSQL (capteurs, indices, événements)
 │    └──▶ disque STORAGE_DIR (fichiers WAV)       │
 └─────────────────────────────────────────────────┘
```

Le **moteur** ne connaît ni le web ni la base : il prend des échantillons et renvoie des chiffres. L'API orchestre ; le frontend affiche. Le même moteur servira dans le navigateur (WebAssembly, RAM-021) et sur l'enregistreur (RAM-024).

## Arborescence

```
Ramage/
├── Cargo.toml              # workspace Rust : engine, api, sensor-sim
├── engine/                 # moteur d'analyse, AUCUNE dépendance (règle R-01)
│   └── src/
│       ├── wav.rs          # lecture / écriture WAV
│       ├── fft.rs          # FFT radix 2 + fenêtre de Hann
│       ├── spectrogram.rs  # STFT, image du spectrogramme
│       ├── indices.rs      # ACI, NDSI (RAM-005), BI (RAM-011)
│       ├── events.rs       # détection d'événements sonores
│       └── synth.rs        # paysages sonores de synthèse
├── api/
│   ├── migrations/         # schéma SQL (migrations SQLx, appliquées au démarrage)
│   └── src/
│       ├── main.rs         # démarrage : migrations, seed, serveur
│       ├── config.rs       # variables d'environnement
│       ├── error.rs        # AppError → réponse JSON
│       ├── models.rs       # structures JSON / base
│       ├── seed.rs         # données de démo
│       ├── storage.rs      # rangement des fichiers WAV
│       └── routes/         # health, sensors, recordings
├── sensor-sim/             # simulateur de capteurs (sans dépendance)
├── frontend/               # Vue 3 + TypeScript + Vite
│   └── src/
│       ├── pages/          # HomePage, SensorPage, RecordingPage
│       ├── components/     # SensorMap, DailyChart, SpectrogramView…
│       ├── lib/            # api.ts (avec repli sur données factices), format.ts, mockData.ts
│       └── types/api.ts    # types des réponses de l'API
└── docker-compose.yml
```

## Modèle de données

| Table | Colonnes principales | Remarques |
|---|---|---|
| `sensors` | `id`, `name`, `habitat` (`forest` / `park` / `garden`), `latitude`, `longitude`, `installed_at` | Clé d'API : RAM-013 · position PostGIS : RAM-017 |
| `recordings` | `id`, `sensor_id`, `recorded_at`, `duration_s`, `aci`, `ndsi`, `bi`, `event_count`, `file_path` | `ndsi` / `bi` NULL tant que RAM-005 / RAM-011 ne sont pas faits ; `file_path` NULL si le son n'est pas conservé |
| `sound_events` | `id`, `recording_id`, `start_s`, `end_s`, `peak_hz` | Supprimés avec l'enregistrement (`ON DELETE CASCADE`) |

Toute évolution du schéma passe par un **nouveau** fichier dans `api/migrations/` (format `AAAAMMJJHHMMSS_description.sql`). On ne modifie jamais une migration déjà fusionnée.

## API

JSON en `camelCase`. Erreurs : `{ "error": "message" }` avec le bon code HTTP.

| Méthode | Route | Description |
|---|---|---|
| GET | `/health` | État de l'API et de la base |
| GET | `/api/sensors` | Capteurs, avec date du dernier son et ACI moyen sur 24 h |
| GET | `/api/sensors/:id` | Un capteur |
| GET | `/api/sensors/:id/daily?days=14` | Moyennes journalières (ACI, NDSI, événements) |
| GET | `/api/sensors/:id/hourly` | Profil horaire — **RAM-008** |
| GET | `/api/recordings?sensor_id=1&limit=20` | Derniers enregistrements d'un capteur (pagination : RAM-009) |
| POST | `/api/recordings?sensor_id=1&recorded_at=<ISO 8601>` | Corps : fichier WAV. Analyse et enregistre. Réponse 201 |
| GET | `/api/recordings/:id` | Un enregistrement et ses événements |
| GET | `/api/recordings/:id/audio` | Le fichier WAV |
| GET | `/api/recordings/:id/spectrogram?width=800&height=160` | Image du spectrogramme (valeurs 0–255) |

Pour tester l'envoi d'un son à la main :

```bash
cargo run -p ramage-sensor-sim -- --out ./sons
curl -X POST "http://localhost:8000/api/recordings?sensor_id=1&recorded_at=2026-12-11T06:30:00Z" \
     -H "Content-Type: audio/wav" --data-binary @sons/capteur-1.wav
```

## Configuration

| Variable | Défaut | Rôle |
|---|---|---|
| `DATABASE_URL` | `postgres://ramage:ramage@localhost:5432/ramage` | Connexion PostgreSQL |
| `CORS_ORIGIN` | `http://localhost:5173` | Origine autorisée pour le frontend |
| `STORAGE_DIR` | `./data/recordings` | Dossier des fichiers WAV |
| `SEED_DAYS` | `14` | Jours de données de démo générés si la base est vide |
| `RUST_LOG` | `info,ramage_api=debug` | Niveau des journaux |
| `RAMAGE_API`, `RAMAGE_SENSORS`, `RAMAGE_INTERVAL_S` | — | Simulateur de capteurs (voir `sensor-sim/src/main.rs`) |
| `VITE_API_URL` | `http://localhost:8000` | URL de l'API vue par le navigateur |
| `VITE_DEMO` | — | `true` pour la démo GitHub Pages (données factices uniquement) |

## Choix techniques

- **Moteur sans dépendance** : la FFT est écrite à la main (une cinquantaine de lignes). C'est plus lent qu'une bibliothèque optimisée, mais le moteur compile partout. Une optimisation est possible plus tard, derrière une *feature* Cargo optionnelle.
- **SQLx en requêtes dynamiques** (`query_as::<_, T>`) plutôt que les macros vérifiées à la compilation : le projet compile sans base de données. Les tests d'intégration (RAM-035) compensent.
- **Analyse dans `spawn_blocking`** : le calcul est synchrone et lourd ; on ne bloque pas les autres requêtes.
- **Spectrogramme envoyé en valeurs brutes** et colorisé côté navigateur : le frontend choisit sa palette.
