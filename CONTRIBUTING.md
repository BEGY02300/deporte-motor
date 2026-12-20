# Contribuer à Deporte de motor

Merci de votre intérêt. Le projet est une présentation statique : HTML, CSS et
JavaScript purs, sans librairie ni étape de compilation.

## Avant de commencer

- Bug : ouvrez une issue avec le modèle **Rapport de bug**.
- Idée : utilisez le modèle **Demande de fonctionnalité**.
- Faille de sécurité : ne créez pas d'issue publique, suivez
  [SECURITY.md](SECURITY.md).
- Pour changer le contenu d'une diapositive ou la structure, discutez d'abord
  de l'approche dans une issue.

## Installation de développement

```sh
git clone https://github.com/BEGY02300/deporte-motor.git
cd deporte-motor
python -m http.server 8000
# puis http://localhost:8000
```

Une connexion Internet est nécessaire pour les photos hébergées sur Wikimedia
Commons. Le fichier `index.html` peut aussi être ouvert directement.

## Vérifications

```sh
python tools/check_site.py   # liens et ressources locales
node --check script.js      # syntaxe du script
```

Testez aussi la présentation dans un navigateur récent : navigation au clavier
(flèches, espace), touche `F`, clic de souris, et affichage sur un écran étroit.

## Style

- HTML sémantique, textes en espagnol pour le contenu pédagogique, interface et
  documentation en français.
- CSS sans framework, thème asphalte/jaune signal existant.
- JavaScript vanille : aucune dépendance externe sans discussion.
- Mise en page 16:9 : vérifiez que les textes restent lisibles après
  redimensionnement.

## Images et crédits

Toute nouvelle image doit :

1. provenir d'une source réutilisable (Wikimedia Commons, par exemple) ;
2. être créditée dans [CREDITS.txt](CREDITS.txt) avec l'auteur et la licence ;
3. être référencée dans [IMAGES.txt](IMAGES.txt) si la correspondance
   diapositive/image change.

N'ajoutez pas d'image dont vous n'avez pas les droits.

## Branches et commits

- Branche dédiée : `feat/...`, `fix/...`, `docs/...`, `chore/...`.
- Messages : `type: description courte` (`feat:`, `fix:`, `docs:`, `ci:`,
  `chore:`).
- Ne poussez jamais directement sur `main`.

## Pull request

1. Les vérifications passent.
2. La description indique les diapositives concernées.
3. Une capture avant/après est bienvenue pour un changement visuel.
4. Aucun fichier personnel ni secret n'est inclus.

## Licence

En proposant une contribution, vous acceptez qu'elle soit distribuée sous la
licence MIT du projet (voir [LICENSE](LICENSE)).
