# Changelog

## Unreleased

## 1.1.0 - 2026-11-30

### Changed

* Compatibilité avec Lizmap Web Client 3.10
* Tests : mise à jour des plugins QGIS Server déjà installés

### Fixed

* Paramètre d'URL `dossiers` : zoom sur les parcelles historiques quand le dossier n'a pas de géométrie
* Paramètres d'URL : apostrophes des parcelles et des dossiers prises en compte dans les filtres

## 1.0.3 - 2026-06-23

### Fixed

* la vérification du projet et de son nom était mal implémenté
* la mise à jour de dossiers

## 1.0.2 - 2026-04-24

### Fixed

* la date de modification du dossier n'est pas liée au changement de parcelles
* utilisation de `nom_dossier` à la place de `id_dossier` pour la gestion des conflits
* ajout d'un commande `cartads:dossiers:update:all` pour mettre à jour tout les dossiers

## 1.0.1 - 2026-01-05

### Fixed

* information into module.xml are not accurate, and the licence is missing.

## 1.0.0 - 2026-01-02

### Added

* Première version du module
