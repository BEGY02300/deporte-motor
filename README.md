# Deporte de motor

![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-site_en_direct-F38020?logo=cloudflare&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-statique-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanille-F7DF1E?logo=javascript&logoColor=black)
[![Vérification du site](https://github.com/BEGY02300/deporte-motor/actions/workflows/check.yml/badge.svg)](https://github.com/BEGY02300/deporte-motor/actions/workflows/check.yml)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-2ea44f)](LICENSE)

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

## Vérifications

```sh
python tools/check_site.py   # liens et ressources locales
node --check script.js      # syntaxe du script
```

Le workflow `check.yml` exécute ces contrôles à chaque pull request.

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

## Contribuer

Les contributions sont bienvenues. Lisez [CONTRIBUTING.md](CONTRIBUTING.md)
avant d'ouvrir une pull request et utilisez les modèles d'issue. En participant,
vous acceptez le [code de conduite](CODE_OF_CONDUCT.md).

## Sécurité

N'ouvrez pas d'issue publique pour une vulnérabilité : utilisez le
signalement privé de l'onglet
[Security](https://github.com/BEGY02300/deporte-motor/security/advisories/new).
Voir [SECURITY.md](SECURITY.md).

## Licence

Distribué sous licence **MIT**. Voir [LICENSE](LICENSE). Les photos gardent
leurs licences respectives (voir [CREDITS.txt](CREDITS.txt)).

## Auteur

Réalisé par Auguste ([@BEGY02300](https://github.com/BEGY02300)).
