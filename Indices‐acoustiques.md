# Indices acoustiques

> ⚠️ **À lire avant tout ticket qui touche à l'analyse** (moteur `engine/`, RAM-004 à RAM-006, RAM-011, RAM-023, RAM-025).

Tous les indices sont calculés à partir du **spectrogramme** : le son est découpé en trames de 512 échantillons (32 ms à 16 kHz), chacune passée dans une FFT avec une fenêtre de Hann. On obtient pour chaque trame `t` l'amplitude `I(t, f)` de chaque bande de fréquence `f` (256 bandes de 31,25 Hz, de 0 à 8 kHz).

## ACI — Acoustic Complexity Index

*Pieretti, Farina & Morri (2011), Ecological Indicators 11(3).* — **implémenté** (`engine/src/indices.rs`)

Pour chaque bande `f`, sur une tranche de 5 secondes :

```
ACI(f) = Σ |I(t+1, f) − I(t, f)|  /  Σ I(t, f)
```

puis on additionne sur toutes les bandes et toutes les tranches. Un chant d'oiseau fait varier l'intensité très vite d'une trame à l'autre : ACI élevé. Un bruit de moteur est presque constant : ACI faible.

⚠️ L'ACI dépend de la durée et de la résolution : on ne compare que des valeurs calculées avec les mêmes réglages (`FFT_SIZE`, `ACI_CHUNK_S`).

## NDSI — Normalized Difference Soundscape Index

*Kasten et al. (2012), Ecological Informatics 12.* — **à implémenter : RAM-005**

```
NDSI = (B − A) / (B + A)
```

- `B` (biophonie) : énergie moyenne entre **2 et 8 kHz** ;
- `A` (anthropophonie) : énergie moyenne entre **1 et 2 kHz**.

Résultat entre −1 (bruit humain dominant) et +1 (sons naturels dominants). Bandes définies par `BIOPHONY_HZ` et `ANTHROPHONY_HZ`.

## BI — Bioacoustic Index

*Boelman et al. (2007), Ecological Applications 17(8).* — **à implémenter : RAM-011**

1. Spectre moyen de l'enregistrement en dB : moyenne de `I(t, f)` sur toutes les trames, puis `20·log10`.
2. Entre 2 et 8 kHz, on soustrait la valeur minimale de ce spectre.
3. BI = aire sous la courbe obtenue (somme des valeurs × largeur d'une bande en kHz).

Plus il y a de sons d'oiseaux, forts et variés en fréquence, plus le BI est élevé.

## Détection d'événements

`engine/src/events.rs` — **version simple implémentée**, améliorations : RAM-006

1. Énergie de chaque trame dans la bande 2–8 kHz, en dB.
2. Bruit de fond = médiane de ces énergies.
3. Une trame est **active** si son énergie dépasse le bruit de fond de `threshold_db` (10 dB).
4. Les trames actives consécutives forment un événement ; on retient sa fréquence la plus intense.

RAM-006 ajoute la fusion des syllabes d'un même chant (silence < `max_gap_s`) et le rejet des clics trop courts (< `min_duration_s`).

## Sons de synthèse

`engine/src/synth.rs` fabrique des paysages sonores réalistes pour les tests et la démo :

| Composant | Comment |
|---|---|
| Fond | bruit blanc léger (vent, feuillage) |
| Trafic | bruit filtré passe-bas + ronflement à 110 Hz |
| Oiseaux | chants de 2 à 6 syllabes, glissements de fréquence entre 2,5 et 7,8 kHz |

`Scene::for_hour(habitat, heure, graine)` règle l'intensité selon l'habitat (forêt, parc, jardin) et l'heure : chœur de l'aube vers 6 h 30, reprise en soirée, quasi-silence la nuit, trafic aux heures de pointe en ville. **Même graine ⇒ même son** : les tests sont reproductibles.

## Pour aller plus loin

- Sueur J. & Farina A. (2015), *Ecoacoustics: the ecological investigation and interpretation of environmental sound*, Biosemiotics 8.
- Paquet R `soundecology` et bibliothèque Python `scikit-maad` : implémentations de référence pour comparer nos résultats (RAM-034).
