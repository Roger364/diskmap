# diskmap

> [🇬🇧 English (default)](README.md) · 🇫🇷 Français (résumé)

![Vue d’ensemble de diskmap](docs/screenshots/diskmap-overview.png)

Explorateur d’espace disque pour Windows : taille, dernière activité, suppression réversible par défaut.

## En bref

- Analyse rapide de l’espace disque (fichiers et dossiers).
- Suppression **réversible par défaut** (corbeille), avec confirmation pour les gros lots.
- Serveur local uniquement (`127.0.0.1`), protections contre le DNS rebinding.
- Benchmarks mesurés, SHA-256 des releases, commit embarqué dans le binaire.

## Installation

Télécharger le dernier `diskmap.exe` depuis les [releases](https://github.com/Roger364/diskmap/releases), ou compiler :

```text
cargo build --release
```

## Limites

- Windows uniquement.
- Le moteur est en Rust ; l’interface et les sondes de test sont en JavaScript/HTML.

## Documentation complète

La documentation détaillée (mesures, tests, incidents, CI) est en anglais dans [README.md](README.md).  
Les notes d’ingénierie sont dans `docs/`.
