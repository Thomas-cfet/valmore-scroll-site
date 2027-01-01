# Valmore, un site qui se raconte au défilement

Page vitrine pour cinq résidences fictives au bord d'un lac. Tout se joue au défilement : on part du lac, on entre dans la maison, on traverse les pièces, puis la caméra plonge dans l'écran d'un ordinateur pour ouvrir l'analyse du projet.

![La page d'accueil](docs/apercu.jpg)

## Comment ça marche

- **Un seul fichier**, `index.html`, sans bibliothèque. Les images sont dans `img/`.
- Le défilement est découpé en segments (film, zoom, pause, volet, panneaux horizontaux, retour au lac). `render(y)` calcule toute la scène à partir de la position, donc remonter la page rejoue l'histoire à l'envers.
- `place()` garde un point précis de chaque photo au même endroit de l'écran pendant le zoom, quelle que soit la taille de la fenêtre.
- La maison en axonométrie et les graphiques sont dessinés en SVG par le script.

## Ouvrir la page

Une page web ne charge pas ses scripts depuis un simple double-clic dans tous les navigateurs. Le plus sûr :

```bash
python -m http.server 8000
```

puis <http://localhost:8000>.

## À savoir

Valmore n'existe pas : noms, surfaces et heures de soleil sont inventés. Les huit images ont été générées avec Gemini. La police Archivo vient de Google Fonts.

---

Projet de Thomas Coiffet, réalisé avec Claude.
