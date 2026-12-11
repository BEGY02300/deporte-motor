# Deporte de motor

![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-site_en_direct-F38020?logo=cloudflare&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-statique-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanille-F7DF1E?logo=javascript&logoColor=black)

Présentation interactive en espagnol sur les sports mécaniques, réalisée pour le cours d'espagnol :
« Me gustan los coches. Me gustan las carreras. »

**Site en ligne (Cloudflare, en direct)** : https://deporte-motor.pages.dev/

## En un coup d'œil

| | |
|---|---|
| Sujet | La Fórmula 1, el WRC, el DTM, el Audi quattro y las 24 Horas de Le Mans |
| Format | 10 diapositives 16:9 en plein écran, navigation au clavier ou au clic |
| Technique | HTML, CSS et JavaScript purs, aucune librairie ni étape de compilation |
| Images | Photos Wikimedia Commons (voir les crédits) |

Les quatre courses du programme :
1. La Fórmula 1
2. El WRC
3. El DTM
4. Las 24 Horas de Le Mans

## Commandes

- Flèches gauche/droite ou barre espace : changer de diapositive
- `F` : plein écran
- Bouger la souris : réafficher les commandes (elles se masquent après inactivité)

## Développement local

```bash
git clone https://github.com/BEGY02300/deporte-motor.git
cd deporte-motor
python -m http.server 8000
# puis ouvrir http://localhost:8000
```

Une connexion Internet est nécessaire pour les photos, chargées depuis Wikimedia Commons.

## Structure

```text
.
├── index.html   # les 10 diapositives et le HUD de navigation
├── style.css    # scène 16:9 mise à l'échelle, thème asphalte/jaune signal
├── script.js    # navigation, mise à l'échelle de la scène, ajustement des textes
├── CREDITS.txt  # auteurs et licences des photos
└── IMAGES.txt   # correspondance images / diapositives
```

## Crédits

Photos : Rick Dikeman (F1), anaberan (WRC), Matt Buck (DTM), Michèle Mouton et Fabrizia Pons
(Audi quattro), Martin Lee (Le Mans), Morio (moteur V10) — détail des licences (CC BY / CC BY-SA)
dans [`CREDITS.txt`](CREDITS.txt).
