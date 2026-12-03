# Documentation du serveur — sources

Ce dépôt contient la source du site de documentation du serveur. Les textes sont écrits en
Markdown dans `docs/`, le site est généré par **MkDocs** avec le thème **Material** et publié
sur GitHub Pages.

- Site publié : <https://fingbel.github.io/ManuelDuJeuDeRole/> (voir *Publication*)
- Règles d'écriture et de relecture : [CONTRIBUTING.md](CONTRIBUTING.md)
- Historique des textes : [CHANGELOG.md](CHANGELOG.md)

## Prérequis

Python 3.12 ou plus récent. Rien d'autre : aucune dépendance JavaScript, aucune police
téléchargée, le site est entièrement statique.

## Installation

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Aperçu local

```powershell
.\.venv\Scripts\python.exe -m mkdocs serve
```

Le site s'ouvre sur <http://127.0.0.1:8000/> et se régénère à chaque enregistrement dans
`docs/` ou `mkdocs.yml`. Pour arrêter le serveur :

```powershell
Get-NetTCPConnection -LocalPort 8000 | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

## Build

```powershell
.\.venv\Scripts\python.exe -m mkdocs build --strict
```

La sortie est écrite dans `site/`, qui est généré et ne doit jamais être commité.

`--strict` transforme en erreur les liens internes cassés et les pages absentes de la `nav` :
c'est la vérification à lancer avant de pousser.

## Structure

| Chemin | Rôle |
| --- | --- |
| `docs/index.md` | Accueil : texte d'introduction uniquement. |
| `docs/.nav.yml` | Ordre des onglets. Les pages, elles, sont trouvées dans l'arborescence. |
| `docs/serveur/` | « Jouer sur le serveur » — introduction et neuf sections numérotées. |
| `docs/ensemble/` | « Jouer ensemble » — introduction, sept chapitres, conclusion, aide-mémoire. |
| `docs/glossaire/` | Le glossaire, page unique, onglet séparé. |
| `.pages.yml` | Configuration de Pages CMS : ce qui est modifiable depuis l'interface d'édition. |
| `overrides/home.html` | Gabarit de l'accueil : bandeau de titre et cartes de destination. |
| `docs/stylesheets/extra.css` | Palette, typographie, bandeau d'accueil, cartes. |
| `mkdocs.yml` | Navigation, thème, extensions Markdown, recherche. |
| `requirements.txt` | Dépendances du site, versions bornées. |
| `.github/workflows/docs.yml` | Publication automatique sur GitHub Pages. |

## Publication

Chaque push sur `main` déclenche le workflow : installation des dépendances, puis
`mkdocs gh-deploy`, qui reconstruit le site et le pousse sur la branche `gh-pages`.

La première fois, GitHub Pages doit être activé à la main :
*Settings* → *Pages* → *Deploy from a branch* → branche `gh-pages`, dossier `/ (root)`.

Ensuite, compter une à deux minutes entre le push et la mise à jour du site.

## Conventions techniques

- Un fichier = une page. Noms sans accent, sans espace, en minuscules.
- Un seul titre de niveau 1 (`#`) par fichier, en première ligne.
- Sections numérotées `## x.y — Titre`. On ne renvoie plus à une section par son numéro,
  mais par un lien, avec une ancre explicite posée sur le titre cible pour que le lien
  survive à une reformulation :

  ```markdown
  ## 2.5 — Séparer les connaissances du joueur et celles du personnage {#connaissances}

  … voir [la séparation IC/OOC](02-interpreter-son-personnage.md#connaissances).
  ```

- Toute page nouvelle ou supprimée est prise en compte automatiquement : la `nav` n'est plus
  écrite à la main, elle est générée depuis l'arborescence par `awesome-nav`, et `docs/.nav.yml`
  ne fixe que l'ordre des onglets. Un fichier ajouté apparaît à la fin de sa section.
- Les couleurs et la typographie se règlent dans `docs/stylesheets/extra.css`, **pas** via
  `primary` et `accent` dans `mkdocs.yml` : Material déclare ses variables sur `<body>`,
  une palette posée sur `:root` serait ignorée. Les surcharges visent donc les mêmes
  sélecteurs.
- Le bandeau d'accueil et les cartes vivent dans `overrides/home.html`, activé par le
  front matter `template: home.html` de `docs/index.md`. Le contenu Markdown ne contient
  aucune navigation : ni sommaire, ni lien de retour, ni pied de page.

## Pièges connus

- **CRLF** : les fichiers sont enregistrés en CRLF sous Windows, `.gitattributes` les
  normalise en LF. Les avertissements `CRLF will be replaced by LF` au commit sont normaux.
- **Fin de vie de Material** annoncée au 5 mai 2027. Son successeur, Zensical, lit le même
  `mkdocs.yml` : le projet a été buildé avec les deux, la sortie est équivalente. La bascule
  ne demandera que de remplacer `mkdocs` par `zensical` dans les commandes et d'adapter la
  publication (`gh-deploy` n'existe pas côté Zensical).
- **Recherche** : index généré au build, pas de service externe. Un ajout de page est pris
  en compte automatiquement.
