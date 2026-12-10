# professor-content

Fichiers de cours de l'appli **Professor** (JSON). L'appli les télécharge au lancement et les lit à la place de ceux livrés dans l'APK : modifier un fichier ici met les cours à jour sans réinstaller l'appli.

- `ia/parcours.json` : formation IA (rechargée à chaud)
- `courses/`, `practice/`, `stories/`, `texts/`, `civ/` : contenu italien, textes, civilisation (pris en compte au lancement suivant)

Le dépôt doit rester **public** (l'appli lit https://raw.githubusercontent.com/theomondoud-byte/professor-content/main/…). N'y mettre aucune donnée personnelle.
