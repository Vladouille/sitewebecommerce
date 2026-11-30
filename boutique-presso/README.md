# Boutique RESSOR (Shopify) – état du chantier

Dossier séparé du site Autoflow : rien ici n'est déployé sur Hostinger.
La boutique vit sur Shopify (boutique « Prinvla », `t1nu75-vm.myshopify.com`, protégée par mot de passe, 0 commande).

## Ce qui est fait (30/11/2026)

| Élément | Où | État |
|---|---|---|
| Copie du thème Horizon | Shopify > Thèmes > « RESSOR – travail (non publié) » | Non publiée. Le thème actif « Horizon » n'est pas modifié. |
| Palette, typo, bandeau, en-tête, pied de page, accroche d'accueil | Copie du thème | Voir « Design » ci-dessous |
| Pages À propos, FAQ, Livraison, Offre professionnels | Shopify > Pages | Créées **non publiées** |
| Page Contact | Shopify > Pages (existait, corps vide) | Corps rempli |
| Menus `ressor-entete`, `ressor-pied-aide`, `ressor-pied-legal` | Shopify > Navigation | Créés ; menus Prinvla non modifiés |
| Politiques (CGV, retours, mentions, confidentialité, livraison, coordonnées) | `contenu/politiques/*.html` | **À coller à la main** : le connecteur n'a pas le droit `write_legal_policies` |

Sources uniques des textes : `contenu/pages/` et `contenu/politiques/`. Toute correction se fait ici, puis est renvoyée dans Shopify.

## Design

- Couleurs : anthracite `#1E1F22` (texte, boutons), blanc cassé `#F7F6F3` (fond), vert sauge `#7A8F7B` (bandeau, accents), gris chaud `#DEDCD6` (séparateurs, fonds de section).
- Règle de contraste : le sauge sert de **fond** avec du texte anthracite (4,7:1, conforme AA). Jamais de texte blanc sur sauge (3,5:1, non conforme), ni de texte sauge sur blanc cassé (3,2:1).
- Typo : Archivo (bibliothèque Shopify), une seule famille en 3 graisses, pour la lisibilité et la vitesse (objectif Lighthouse mobile ≥ 90).
- Bandeau : « Livraison offerte · Retours sous 30 jours · Garantie 2 ans ». « Paiement en 3x/4x » sera ajouté **seulement** quand l'app de paiement fractionné sera active au paiement (sinon : « déclaration trompeuse » chez Google).

## Nom de marque : RESSOR (nom de travail)

Évoque « ressort » (rebondir) et « se ressourcer ». Six lettres, se prononce de la même façon en français et en anglais, aucune connotation médicale, orthographe inventée donc plus facile à protéger.
**Non vérifié** : `ressor.com` est déjà pris ; ni `ressor.fr` ni la base INPI n'ont pu être consultés d'ici. À faire avant d'acheter quoi que ce soit (voir `A_FAIRE_A_LA_MAIN.md`).
