# Truck Planner — première version installable

## Ce que contient cette version
- Préparation et sauvegarde locale d'une tournée
- Étapes / clients
- Checklist de contrôle avant départ
- Repères pédagogiques de temps de conduite
- Liste de véhicules
- Carnet de notes d'entretien
- Quiz transport routier
- Export et suppression des données locales
- Mode PWA avec mise en cache pour une utilisation hors connexion après première visite

## Coût
Le code ne nécessite aucun abonnement ni service payant. Pour l'installation PWA sur iPhone, le site doit être publié en HTTPS. GitHub Pages propose un hébergement statique gratuit (sous réserve des conditions de GitHub).

## Mise en ligne gratuite avec GitHub Pages
1. Crée un compte GitHub gratuit si tu n'en as pas.
2. Crée un nouveau dépôt public nommé `truck-planner`.
3. Ajoute les fichiers `index.html`, `manifest.webmanifest`, `sw.js` et `icon.svg` à la racine du dépôt.
4. Dans le dépôt, ouvre **Settings → Pages**.
5. Dans **Build and deployment**, choisis **Deploy from a branch**, puis `main` et `/ (root)`, et enregistre.
6. Attends que GitHub affiche l'adresse du site dans la page Pages.

## Installation sur iPhone
1. Ouvre l'adresse HTTPS de ton application dans Safari.
2. Appuie sur le bouton Partager.
3. Choisis **Sur l'écran d'accueil**.
4. Active **Ouvrir comme app web** si l'option apparaît, puis Ajouter.

Sur Android : ouvre le site dans Chrome, puis menu ⋮ → Installer l'application ou Ajouter à l'écran d'accueil.

## Limites importantes
- Les données sont stockées sur le navigateur de l'appareil (localStorage). Elles ne se synchronisent pas entre appareils et peuvent être perdues si les données du navigateur sont effacées. Utilise régulièrement l'export JSON.
- Le calcul de tournée n'utilise pas encore de cartographie, de trafic en direct ni de routage poids lourd.
- Les repères réglementaires sont pédagogiques et ne remplacent pas le chronotachygraphe, la réglementation applicable ou les procédures de l'entreprise.
- Ce prototype n'est pas publié sur l'App Store ou Google Play.
