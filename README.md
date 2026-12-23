# Yela Jus

Site de commande de Yela Jus. Le client remplit son panier et envoie sa commande par WhatsApp.

## Modifier le site

Tout se trouve dans `index.html`, sous le titre « À PERSONNALISER » :

- `WHATSAPP` et `TELEPHONE` : numéro qui reçoit les commandes
- `DATES` : dates proposées et heure limite de chacune (heure de Dakar)
- `VENTE_CONTINUE` : après la dernière date, `true` laisse le client proposer sa date, `false` ferme les commandes
- `ZONES` : frais de livraison par zone
- `RETRAIT` : lieu et horaires de retrait
- `JUS` et `PACKS` : noms, prix et descriptions (`dispo:false` affiche « Épuisé »)
- `PAIEMENTS` : moyens de paiement

Les photos sont dans le dossier `img`.

## Mise en ligne

Le site est fait pour GitHub Pages : Settings > Pages > Deploy from a branch > `main` > `/ (root)`.
