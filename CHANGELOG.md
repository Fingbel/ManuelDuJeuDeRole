# Historique

Toutes les évolutions notables du manuel sont consignées ici.

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) ; les versions sont datées, dans l'ordre décroissant.

## [Non publié]

### Ajouté

- **Le guide du survivant** : manuel pratique du serveur en dix sections (bienvenue, bases du RP,
  création de personnage, Fear RP et Pain RP, jeu avec les autres, affrontements, mort RP, coma,
  retour en zone, règles de vie, staff, glossaire). Le site présente désormais deux parties
  distinctes : le manuel de principes et le guide pratique.
- Site de lecture statique : MkDocs + thème Material, recherche en français, mode sombre,
  navigation par onglets, page « Version intégrale » pour la lecture continue et l'export PDF.
- Workflow `.github/workflows/docs.yml` publiant le site sur GitHub Pages à chaque push sur `main`.

### Modifié

- Le chapitre « Jouer devant un public » est supprimé. Il ne portait aucune règle propre au
  serveur : tout ce qu'il énonçait découlait de la séparation entre ce que sait le joueur et ce
  que sait son personnage, déjà traitée au chapitre 2. Son ton prescriptif — une liste de
  consignes adressées aux streamers — n'avait pas sa place dans un texte de fond. Les chapitres
  suivants sont renumérotés, et le principe correspondant quitte l'aide-mémoire.
- Le glossaire devient un onglet à part entière (`docs/glossaire/`) : c'est une page de
  consultation, pas une étape de lecture. « Jouer sur le serveur » repasse à neuf sections,
  et les seize termes sont classés par ordre alphabétique.
- Les deux documents adoptent la même forme et la même arborescence : un dossier par document
  (`docs/serveur/`, `docs/ensemble/`), une page par section, une introduction en `index.md`,
  titres numérotés `1.` à `10.` dans les deux cas. « Avant-propos » devient l'introduction de
  « Jouer ensemble », « Conclusion » et « Aide-mémoire » deviennent ses sections 9 et 10.
- Séparation du contenu et de la navigation : les fichiers Markdown ne contiennent plus que
  le titre et la prose. Les liens de retour au sommaire, les sommaires internes et le
  sommaire détaillé de l'accueil sont supprimés ; la navigation est assurée par les onglets,
  la barre latérale, les liens précédent/suivant et la recherche. Le bandeau et les cartes de
  l'accueil sont déplacés dans `overrides/home.html`.
- Fins de ligne normalisées en LF dans tout `docs/`.
- Dédoublonnage des deux documents : « Pour bien débuter » est fusionné dans
  « Bienvenue dans le jeu de rôle » (section *Premiers pas*), et le petit glossaire du manuel est
  supprimé au profit de celui du guide, qui est plus complet.
- Renvois numérotés remplacés par des liens vers les sections, avec des ancres explicites.
- Le guide passe avant le manuel dans la navigation et les sommaires.

### Supprimé

- Plugin `print-site` et page « Version intégrale » : elle n'était pas utilisée, et son absence
  lève le seul obstacle à un changement de générateur (Zensical).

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
