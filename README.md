# Odyssey Live — décors officiels

Bibliothèque de décors officielle d'**Odyssey Live** : meubles, objets et sols vus de dessus, à poser dans les lieux de vos aventures.

## Installer

Dans Odyssey Live, ouvrez le **Studio d'aventures** › **📦 Sources GitHub**. Ce dépôt y figure déjà comme source officielle. Choisissez **Voir le contenu**, cochez les décors voulus, puis **Installer**. Quand une nouvelle version est publiée, utilisez **Chercher les mises à jour** : un aperçu montre ce qui change, et rien de ce que vous avez modifié sur votre PC n'est écrasé.

## Contenu

Chaque décor est un dossier `bibliotheque/<type>/<id>/` avec :

- `element.json` : la fiche au format `odyssey-decor` (nom, description, tags, taille en cases, pose, auteur, licence, source) ;
- son image (`image.png`), si le décor en a une. Les décors sans image sont dessinés par le jeu.

Types : `objet`, `fond`, `sol`, `mur`, `ambiance`, `modele-lieu`. Le format complet est décrit dans `formats/FORMATS.md` (§6 et §12) de l'outil Odyssey Live.

## Licences

Chaque fiche indique sa licence :

- `CC0-1.0` : domaine public ;
- `genere-ia` : image générée par IA pour l'équipe Odyssey Live (l'outil est indiqué dans `source.outil`, et le prompt dans `source.prompt` quand il est connu). Vous pouvez l'utiliser librement dans vos aventures Odyssey Live, y compris celles que vous publiez.

Aucune image n'est une copie d'une œuvre existante. Les décors ne portent ni marque, ni logo, ni texte.

## Contribuer

Les propositions sont bienvenues (pull request) aux conditions suivantes :

- une seule fiche `element.json` valide par dossier, dont l'`id` est le nom du dossier ;
- une licence `CC0-1.0` ou `genere-ia` uniquement, avec `auteur` et `source` renseignés ;
- aucune marque, aucun logo, aucun personnage ni objet reconnaissable d'une œuvre protégée ;
- seulement des données : json, png, jpg, webp, md, txt.

Une nouvelle version est publiée sous la forme d'une étiquette `vX.Y.Z`.

---

*Official set props for Odyssey Live: install them from the Studio › GitHub Sources. Each prop declares its own licence: CC0-1.0, or `genere-ia` (AI-generated for the Odyssey Live team, free to use in your Odyssey Live adventures).*
