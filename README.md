# WOE CS

WOE CS (anciennement CimentStock) est un logiciel de gestion pour les dépôts de ciment : ventes, achats, stock au sac près et crédits clients. Il marche sans internet et vos données restent sur votre ordinateur. Le fichier à télécharger porte encore l'ancien nom.

[Télécharger WOE CS](https://github.com/dekopigold/cimentstock-telechargement/releases/latest/download/CimentStock.zip) (Windows 64 bits, environ 70 Mo). L'essai est complet et gratuit pendant 30 jours.

[![Tableau de bord de WOE CS](https://produits.pierredegboevi.com/cimentstock/tableau.webp)](https://produits.pierredegboevi.com/cimentstock/)

Les noms et les chiffres de cette capture sont des données de test. D'autres images sont sur la [page de WOE CS](https://produits.pierredegboevi.com/cimentstock/).

## Ce que fait le logiciel

- Ventes au prix détail ou gros, au comptant ou à crédit, avec facture PDF et montant en lettres.
- Stock en sacs et en tonnes, calculé à chaque vente et à chaque arrivage, sur un ou plusieurs dépôts.
- Fiche par client : plafond de crédit, paiements partiels, relevé de compte.
- Achats avec transport réparti sur les sacs, coût moyen et dette par fournisseur.
- Tableau de bord : ventes du jour, encaissements (espèces, T-Money, Flooz), marge et stock bas.
- Comptes séparés pour le patron et les vendeurs, et copie automatique des données chaque jour.

Trois modules s'ajoutent si vous en avez besoin : la caisse du jour, les devis avec bons de livraison, et les états financiers (la liasse du Système Minimal de Trésorerie à déposer à l'OTR). Ils sont tous ouverts pendant l'essai.

## Installation

1. Téléchargez CimentStock.zip sur l'ordinateur principal du dépôt, puis faites un clic droit dessus et choisissez « Extraire tout ».
2. Dans le dossier extrait, faites un clic droit sur `installer.ps1`, choisissez « Exécuter avec PowerShell » et acceptez la demande d'administrateur.
3. Ouvrez le raccourci « WOE CS » sur le bureau.
4. Connectez-vous avec l'identifiant `admin` et le mot de passe `admin`. Le logiciel vous demande aussitôt d'en choisir un nouveau.
5. Dans Paramètres, saisissez le nom de l'entreprise et choisissez le dossier de sauvegarde. Créez ensuite vos produits et vos fournisseurs, puis entrez le stock de départ avec Stock > Inventaire.

Si Windows refuse de lancer le script, ouvrez PowerShell en administrateur dans ce dossier et tapez :

```powershell
powershell -ExecutionPolicy Bypass -File installer.ps1
```

Les autres postes du magasin n'ont rien à installer. Ils ouvrent dans leur navigateur l'adresse affichée à la fin de l'installation. La première fois, le navigateur affiche « connexion non privée », car le certificat est créé par le logiciel : cliquez sur « Paramètres avancés », puis « Continuer ».

Le fichier `LISEZMOI.txt`, dans le dossier, explique aussi les sauvegardes, la restauration et le mot de passe perdu.

## Mise à jour

Téléchargez la nouvelle version et relancez `installer.ps1`. Vos données sont conservées. Les changements de chaque version sont dans les [notes de version](https://github.com/dekopigold/cimentstock-telechargement/releases).

## Prix après l'essai

| Formule | Par mois | Par an | Pour qui |
|---|---|---|---|
| Essentiel | 6 000 FCFA | 60 000 FCFA | Un petit dépôt tenu par le patron |
| Pro | 12 000 FCFA | 120 000 FCFA | Avec un ou deux vendeurs. Graphiques, installation chez vous et formation comprises |
| Complet | 18 000 FCFA | 180 000 FCFA | Tout Pro, les trois modules et une visite chaque trimestre |

Seul le PC principal a besoin d'une licence : les autres postes du magasin s'y connectent sans rien payer de plus. Avec la formule Pro, un module coûte 8 000 FCFA, une seule fois.

Pour continuer après 30 jours, ouvrez le menu Licence, copiez le code de l'ordinateur et envoyez-le sur WhatsApp. Vous recevez une clé à coller dans le même menu.

Sans clé, vous pouvez toujours consulter vos données, imprimer les factures et exporter vers Excel. Seuls les nouveaux enregistrements sont bloqués.

## Contact

[WhatsApp : +228 91 51 20 41](https://wa.me/22891512041?text=Bonjour%20Pierre%2C%20je%20vous%20%C3%A9cris%20au%20sujet%20de%20WOE%20CS.)

WOE CS est édité par DEKOPI GOLD, à Lomé. Pour une quincaillerie, voyez [Lotus QS](https://github.com/dekopigold/lotusqs-telechargement).
