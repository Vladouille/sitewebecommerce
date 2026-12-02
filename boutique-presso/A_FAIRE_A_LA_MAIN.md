# Actions à faire à la main (dans cet ordre)

Lien de base de l'admin : https://admin.shopify.com/store/t1nu75-vm

## Bloquant avant publication de « RESSOR v2 » (relevé le 02/12/2026)

- **Photos produit marquées « LEAMAI pro »** : les 4 photos (et donc les bottes livrées) portent une autre marque que RESSOR. Vendre sous le nom RESSOR un produit siglé LEAMAI expose à un refus Google Merchant Center (marque incohérente entre le titre, le champ fournisseur et les images) et à un risque de pratique trompeuse. Trois options : (a) obtenir du fournisseur une version sans logo ou à ton logo (marque blanche) et de nouvelles photos ; (b) vendre sous la marque LEAMAI, avec RESSOR comme nom de boutique, si le fournisseur t'y autorise par écrit ; (c) au minimum, des photos sans logo visible, à condition que le produit livré soit identique. Les images du site se remplacent dans l'éditeur sans toucher au code.
- **Format du prix** : il s'affiche « €599,00 » au lieu de « 599,00 € ». Paramètres > Général > Devise de la boutique > Modifier le format : `{{amount_with_comma_separator}} €` et `{{amount_with_comma_separator}} € EUR`. https://admin.shopify.com/store/t1nu75-vm/settings/general
- **9 liens du pied de page sur 11 mènent à une page introuvable** : les 4 pages (À propos, Livraison, FAQ, Offre pros) sont encore non publiées, et 5 politiques (CGV, retours, mentions légales, livraison, coordonnées) n'ont pas été collées. Publier les pages et coller les politiques (voir plus bas) avant de publier le thème.

## Bloquant avant tout investissement

1. **Vérifier le nom RESSOR** : recherche sur https://data.inpi.fr (classes 10 et 28 au minimum, plus EUIPO si vente UE), puis disponibilité de `ressor.fr` chez un registraire. Si le nom est pris, me le dire : je change le nom dans tous les fichiers d'un coup.
2. **Renommer la boutique** « Prinvla » en « RESSOR » : https://admin.shopify.com/store/t1nu75-vm/settings/general (le logo texte et le « © 2026 » du pied de page lisent ce nom).
3. **Email de la boutique** : remplacer `contact.autoflow1@gmail.com` (adresse d'Autoflow) par une adresse au nom de la marque, par ex. contact@ressor.fr, dans le même écran. Google compare les coordonnées entre le site et Merchant Center : un email d'une autre activité nuit à la cohérence.
4. **Archiver** (pas supprimer) le produit « Pince à boules de neige PRINVLA » : https://admin.shopify.com/store/t1nu75-vm/products. Sinon il apparaît dans le catalogue et dans le flux Google. Je peux le faire si tu me donnes ton OK.

## Politiques légales (le connecteur ne peut pas les écrire)

Écran : https://admin.shopify.com/store/t1nu75-vm/settings/legal

Pour chacune, ouvrir le fichier, copier le HTML, et dans Shopify cliquer sur l'icône « </> » de l'éditeur avant de coller :

| Politique Shopify | Fichier |
|---|---|
| Conditions générales de vente | `contenu/politiques/cgv.html` |
| Politique de remboursement | `contenu/politiques/retours.html` |
| Mentions légales | `contenu/politiques/mentions-legales.html` |
| Politique de confidentialité (remplace le modèle Prinvla) | `contenu/politiques/confidentialite.html` |
| Politique d'expédition | `contenu/politiques/livraison.html` |
| Coordonnées | `contenu/politiques/coordonnees.html` |

Ne pas les coller avant d'avoir rempli les `[À COMPLÉTER]`, ou alors les recoller ensuite.

## Conformité produit (sans cela, ne pas vendre)

5. Obtenir du fournisseur : **déclaration UE de conformité (CE)**, nom et adresse du fabricant, **personne responsable dans l'UE** (règlement GPSR 2023/988), notice en français.
6. Adhérer à un **éco-organisme** pour les équipements électriques et électroniques ET pour les batteries (par ex. ecosystem), obtenir l'identifiant unique (IDU) et le montant d'éco-participation.
7. **Douane** : si le colis part de Chine, une commande de 599 € dépasse le seuil de 150 € de l'IOSS. Sans expédition « DDP » (droits et taxes payés par l'expéditeur), le client paie la TVA et les frais de dédouanement au livreur, ce qui garantit plaintes, refus de colis et litiges. Exiger le DDP par écrit du fournisseur. Les CGV et la page Livraison ont une phrase à activer seulement si c'est confirmé.
8. **Médiateur de la consommation** : signer une convention (par ex. CM2C, Medicys…) et reporter son nom, son adresse et son site.

## Garantie commerciale de 2 ans

9. Décider ce qu'elle apporte **de plus** que la garantie légale (qui dure déjà 2 ans) et le noter dans l'article 10 des CGV. Sans avantage réel, afficher « Garantie 2 ans » dans le bandeau présente un droit légal comme un argument propre à l'offre, ce que le Code de la consommation qualifie de pratique trompeuse (art. L121-4). Options simples : frais d'envoi pris en charge en cas de panne, remplacement direct, batterie couverte.

## Paiement

10. Activer Shopify Payments : https://admin.shopify.com/store/t1nu75-vm/settings/payments
11. Installer l'app de paiement 3x/4x, puis me prévenir : j'ajoute la mention au bandeau, à la FAQ et aux CGV (art. 6).

## Livraison (réglages Shopify)

12. Zone France, tarif « Livraison offerte » à 0 €, avec le délai 8 à 15 jours ouvrés : https://admin.shopify.com/store/t1nu75-vm/settings/shipping

## Cookies

13. Activer la bannière de consentement Shopify pour l'UE : https://admin.shopify.com/store/t1nu75-vm/settings/customer_privacy

## Plus tard (après mon contrôle final et ton OK)

14. Publier le thème « RESSOR – travail (non publié) ».
15. Publier les pages.
16. Retirer le mot de passe de la boutique : https://admin.shopify.com/store/t1nu75-vm/online_store/preferences
