# Politique de sécurité

## Versions couvertes

Le site est statique et déployé en continu sur
https://deporte-motor.pages.dev/. Seule la version actuellement en ligne est
couverte.

## Signaler une vulnérabilité

**N'ouvrez pas d'issue publique** pour une faille : elle serait visible avant
qu'un correctif soit déployé.

1. Ouvrez l'onglet [Security](https://github.com/BEGY02300/deporte-motor/security)
   du dépôt.
2. Cliquez sur **Report a vulnerability**.
3. Décrivez le problème dans le formulaire privé.

Aucune adresse e-mail de sécurité n'est publiée pour l'instant ; ce
formulaire est le canal officiel.

## Ce que le site fait

Deporte de motor est une présentation pédagogique entièrement statique :

- aucun compte, formulaire, cookie de suivi ou base de données ;
- les diapositives sont pilotées par `script.js` dans le navigateur ;
- les photos sont chargées depuis Wikimedia Commons, ce qui implique une
  requête vers ce domaine tiers (voir [CREDITS.txt](CREDITS.txt)) ;
- le reste du contenu est servi par Cloudflare Pages.

## Périmètre

Sont pertinents : injection de code (XSS) via un paramètre d'URL ou un contenu
de diapositive, fuite de données locales, mauvaise configuration des en-têtes
de sécurité, lien ou image pointant vers un domaine compromis.

Les fautes d'orthographe, problèmes d'affichage ou erreurs historiques peuvent
être signalés via une issue normale.

## Ce qu'il ne faut jamais joindre

- Une adresse e-mail, un jeton ou une donnée d'un compte réel.
- Le contenu du stockage local du navigateur.
- Une capture montrant votre barre d'adresse ou vos onglets personnels.

## Bonnes pratiques

- Le site n'a besoin ni de votre position, ni de votre caméra, ni de votre
  micro.
- Ne collez jamais de données sensibles dans l'URL d'une présentation.
