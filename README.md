# Géocodeur : globe et coordonnées GPS

Page web autonome (un seul fichier HTML, sans installation ni build) pour trouver les coordonnées GPS d'un lieu, ou l'inverse.

Ouvre [`GeoForGitHub.html`](GeoForGitHub.html) dans un navigateur et c'est prêt.

## Fonctionnalités

- **Globe interactif** : fais-le glisser pour le tourner, pince pour zoomer, appui long pour poser un repère.
- **Recherche d'adresse ou de lieu**, avec autocomplétion :
  - [Base Adresse Nationale](https://adresse.data.gouv.fr) (`api-adresse.data.gouv.fr`) pour les adresses françaises ;
  - [Photon](https://photon.komoot.io) pour le reste du monde ;
  - [Recherche d'entreprises](https://recherche-entreprises.api.gouv.fr) pour trouver une entreprise française.
- **Latitude et longitude** du repère, avec un bouton pour copier chacune.
- **Ma position** : centre le globe sur la position de l'appareil (géolocalisation du navigateur).
- Carte détaillée avec les tuiles vectorielles [OpenFreeMap](https://openfreemap.org).

## Technologies

- HTML, CSS et JavaScript, sans framework.
- [d3-geo](https://github.com/d3/d3-geo), [topojson-client](https://github.com/topojson/topojson-client) et [world-atlas](https://github.com/topojson/world-atlas) pour le globe, chargés depuis jsDelivr.

## Publier avec GitHub Pages

1. **Settings**, puis **Pages**, puis *Deploy from a branch*, branche `main`, dossier `/ (root)`.
2. La page sera servie à `https://<utilisateur>.github.io/geocodeur/GeoForGitHub.html`.

Pour l'avoir à la racine de l'adresse, renomme le fichier en `index.html`.

> La géolocalisation ne marche qu'en HTTPS ou en local (`localhost`), ce qui est le cas sur GitHub Pages.

## Crédits

Données cartographiques © [OpenStreetMap](https://www.openstreetmap.org/copyright), [OpenMapTiles](https://openmaptiles.org), [OpenFreeMap](https://openfreemap.org).
