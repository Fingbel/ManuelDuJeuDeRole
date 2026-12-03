# Historique

Toutes les évolutions notables du manuel sont consignées ici.

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) ; les versions sont datées, dans l'ordre décroissant.

## [Non publié]

### Ajouté

- Site de lecture statique : MkDocs + thème Material, recherche en français, mode sombre,
  navigation d'un chapitre à l'autre et page « Tout le manuel » pour la lecture continue
  et l'export PDF (`print-site`).
- Workflow `.github/workflows/docs.yml` publiant le site sur GitHub Pages à chaque push sur `main`.

### À faire

- Décider de la licence du texte.
- Relire les renvois internes entre chapitres (2.5, 4.9, 6.2).

## [0.1.0]

### Ajouté

- Import du manuel dans un dépôt de documentation versionnée.
- Découpage en un fichier par chapitre dans `docs/`, avec sommaire détaillé.
- `README.md` en page d'accueil, `CONTRIBUTING.md` pour le workflow de contribution.

### Modifié

- Texte du manuel : mise en forme Markdown (séparation des paragraphes, sous-sections numérotées en titres `##`). Aucune reformulation.
