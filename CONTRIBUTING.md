# Contribuer

Ce dépôt contient un texte de référence : les modifications sont bienvenues, mais elles se discutent avant d'être appliquées. Une faute corrigée ne se discute pas ; un ajout de fond, si.

## Signaler ou proposer

Ouvrez une issue en décrivant le point de manière précise :

- **Correction** : citez le passage (chapitre, sous-section) et la correction proposée.
- **Ajout** : expliquez le manque que le texte laisse et à quel lecteur il nuit.
- **Suppression ou réécriture** : justifiez en quoi le passage actuel pose problème.

Une issue qui cite le passage concerné est plus facile à traiter qu'une remarque générale sur le ton du manuel.

## Modifier le texte

1. Créez une branche : `fix/coquille-chapitre-4`, `docs/precision-economie`, `style/reformulation-3-5`.
2. Faites une modification par branche. Un commit = une intention.
3. Ouvrez une pull request en rappelant l'issue correspondante et en résumant le changement.
4. Attendez la relecture. Une PR peut être discutée, amendée ou refusée.

Messages de commit, en français, à l'impératif :

```
fix: corrige une coquille au 4.2
docs: précise le rôle du staff au 4.6
style: allège la formulation du 8.3
```

## Prévisualiser en local

Le site est généré par MkDocs + Material. Une seule fois, dans le dossier du projet :

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Ensuite, pour lire et relire :

```powershell
.\.venv\Scripts\python.exe -m mkdocs serve
```

Le site s'ouvre sur <http://127.0.0.1:8000/> et se régénère à chaque enregistrement. Pour arrêter le serveur :

```powershell
Get-NetTCPConnection -LocalPort 8000 | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

Le dossier `site/` est le résultat du build : il n'est jamais commité, `.gitignore` s'en charge.

## Règles d'écriture

- **Français**, ton du manuel : sobre, à la deuxième personne, sans jargon.
- **Pas de réécriture silencieuse.** Déplacer, corriger ou reformuler sont trois opérations différentes ; dites laquelle vous faites.
- **Une idée par paragraphe**, paragraphes séparés par une ligne vide (sinon Markdown les fusionne).
- **Typographie** : apostrophe typographique (`'`), tiret cadratin (` — `) pour les incises et les titres de sous-section, guillemets français (`« »`).
- **Titres** : un seul `#` par fichier (le titre du chapitre), les sous-sections numérotées en `##` (`## 4.3 — La proportionnalité des conséquences`).
- **Deux documents, deux registres.** Le *manuel* reste un texte de principes : pas de durée, pas de sanction, pas de procédure. Les règles concrètes du serveur vont dans le *guide du survivant* (`docs/guide/`), et les sanctions dans le règlement du serveur, que ces textes ne font que citer.
- **Structure** : un fichier par chapitre dans `docs/`, un fichier par section dans `docs/guide/`, noms sans accent.

## Structure des fichiers

- Un dossier par document (`docs/serveur/`, `docs/ensemble/`), une page par section, nommée sans accent et préfixée par son numéro : `04-les-limites-du-conflit.md`.
- Chaque document commence par son `index.md` (introduction) et se termine par ses pages de clôture numérotées comme les autres.
- **Le contenu ne porte aucune navigation.** Pas de lien « retour au sommaire », pas de sommaire interne, pas de pied de page : la navigation est rendue par le thème (onglets, barre latérale, liens précédent/suivant, recherche).
- Toute page nouvelle ou supprimée est prise en compte automatiquement : la navigation est générée depuis l'arborescence, et `.nav.yml` ne fixe que l'ordre des onglets. Un fichier ajouté apparaît à la fin de sa section ; son préfixe numérique décide de sa place.
- Les pages s'éditent aussi depuis Pages CMS (`pagescms.org`), décrit par `.pages.yml` : l'éditeur voit un formulaire, chaque enregistrement devient un commit, et le titre se modifie dans le corps de la page.
- La page d'accueil n'est pas éditable depuis le CMS, volontairement : son front matter (`template: home.html`, `hide:`) pilote le gabarit du site. Le bandeau et les cartes de destination vivent dans `overrides/home.html`.
- Toute modification de fond se note dans `CHANGELOG.md`.

## Relecture

Une PR est fusionnée quand :

- le texte respecte le ton et la typographie ci-dessus ;
- le découpage en fichiers et le sommaire restent cohérents ;
- personne ne s'y oppose plus d'une semaine après la dernière réponse.
