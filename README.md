# Thème WordPress du PRH68

Le thème sur mesure du site du **Pôle Ressources Handicap du Haut-Rhin**, que j'ai développé pendant mon stage de 2ᵉ année de BUT MMI (avril à juin 2026).

**Site en ligne : https://prh68.fr**

Le PRH68 accompagne les professionnels de la petite enfance et de l'enfance dans l'accueil des enfants en situation de handicap. Le site présente le pôle, ses ressources et les témoignages des professionnels.

## Ce que j'ai fait

- Un **thème WordPress complet**, sans constructeur de pages : un modèle PHP, une feuille de style et un script par page (accueil, professionnels, outils de terrain, témoignages, observatoire, formulaires, pages légales)
- Des **contenus modifiables par l'équipe** depuis l'administration grâce à **ACF** (champs synchronisés en JSON dans `acf-json/`)
- Deux types de contenus personnalisés : les **témoignages** et les **outils de terrain**
- Deux **formulaires en AJAX** pour proposer un témoignage (texte ou enregistrement audio) ou un outil : vérification par nonce, nettoyage des données, création du contenu dans WordPress et e-mail de notification à l'équipe
- Le chargement des CSS et JS **seulement sur les pages qui en ont besoin**
- Les animations et le menu en JavaScript, sans librairie

## L'extension sur mesure

Le site s'appuie aussi sur une extension WordPress maison, dans un dépôt séparé. Elle gère les **événements** et le **prêt de mallettes pédagogiques**, avec ses propres tables en base de données, une interface d'administration et des formulaires de réservation et de contact.

Elle avait été commencée avant moi par un autre groupe d'étudiants, mais elle ne fonctionnait pas. J'en ai fait une **refonte totale**.

## Structure

```
page-*.php          un modèle par page
css/style-*.css     une feuille de style par page
js/*.js             un script par page
inc/cpt.php         types de contenus (témoignages, outils de terrain)
inc/acf-fields.php  champs ACF
inc/ajax-handlers.php  traitement des formulaires
inc/scripts.php     chargement des CSS et JS
acf-json/           groupes de champs ACF
```

## Installation

1. Copier le dossier dans `wp-content/themes/` d'une installation WordPress
2. Installer et activer l'extension **Advanced Custom Fields**
3. Activer le thème PRH68 et synchroniser les champs ACF depuis l'administration
