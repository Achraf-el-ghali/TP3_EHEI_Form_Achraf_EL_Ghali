# TP 3 – Les formulaires en Symfony

Nom : Achraf EL Ghali  / Groupe : F

## Rapport synthétique

Ce travail pratique consiste à rendre une page HTML statique dynamique en l’intégrant dans un projet Symfony, en utilisant le moteur de templates Twig ainsi que le système de formulaires Symfony.

### Travaux effectués

- Conversion de la page produit HTML fournie en une vue dynamique avec Twig.
- Mise en place d’un **Form Type Symfony** pour le formulaire « Add to Cart », comprenant :
  - Un champ pour la quantité
  - Un champ pour la couleur
  - L’activation de la protection CSRF
- Développement d’un **contrôleur Symfony** permettant de :
  - Afficher la page produit
  - Traiter la soumission du formulaire
  - Récupérer et afficher les données saisies par l’utilisateur
- Intégration de **Bootstrap 5.3** afin de respecter le design demandé.
- Validation du bon fonctionnement du formulaire par l’affichage des données après soumission.

L’ensemble du formulaire est entièrement géré par Symfony et le rendu final est conforme au modèle fourni dans l’énoncé.

## Aperçu du projet

### Page produit avec formulaire
![Page produit](screenshots/screen1.png)

### Résultat après soumission du formulaire
![Résultat du formulaire](screenshots/screen2.png)

