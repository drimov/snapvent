# PRD — snapvent

## Idea validation
### Problem
Lors d'un événement (mariage, anniversaire, soirée), les photos et vidéos sont prises par un
prestataire et par de nombreux invités avec leur téléphone. L'organisateur (le couple, la
personne qui fête, ou le professionnel qui gère l'événement) doit ensuite récupérer tous ces
fichiers auprès de chacun : chaque personne doit les lui envoyer elle-même. Les canaux utilisés
aujourd'hui ne sont pas encore connus — à vérifier auprès d'organisateurs.

Ce que ça coûte : beaucoup de temps pour récupérer et trier, des médias perdus, et une qualité
dégradée par les canaux d'envoi. Non chiffré à ce jour.

### Target users
- **Organisateur** — un particulier (couple, anniversaire, soirée) ou un professionnel (wedding
  planner, gérant de salle). Il crée et nomme l'événement, fixe sa date d'ouverture, peut le
  fermer plus tôt, modère, exclut
  un perturbateur, et récupère l'ensemble des médias (pour lui ou pour le remettre à son client).
- **Invité** — toute personne présente qui a scanné le QR code : invités, client du
  professionnel, photographes prestataires. Sans compte, il voit la galerie de l'événement en
  direct et y envoie ses photos et vidéos tant que l'événement est ouvert.

Contexte d'usage : surtout sur mobile pendant l'événement, mais aussi tablette et PC.

| Rôle | Voir la galerie | Envoyer | Supprimer | Exclure un invité | Télécharger le zip |
|---|---|---|---|---|---|
| Organisateur | oui, depuis son espace, y compris après la fermeture | — | tout média, tant que l'événement est ouvert | oui, tant que l'événement est ouvert | oui, après la fermeture |
| Invité | oui, tant que l'événement est ouvert | oui, tant que l'événement est ouvert | ses propres médias, tant que l'événement est ouvert | non | non |
| Invité exclu | non | non | non | non | non |

Aucun média ne se télécharge à l'unité, pour personne.

Un invité = un appareil reconnu + le nom et le prénom saisis. C'est cette identité qui porte le
filtre par auteur, la suppression de « ses propres » médias, son dossier dans le zip, l'exclusion
et le décompte des contributeurs du signal. Deux invités homonymes sont distingués partout. Un
invité qui change d'appareil devient un autre invité.

### Hypothesis to verify
Sans application ni compte, une large part des invités partage ses photos et vidéos.

Signal : lors d'un premier événement test, au moins 40 % des invités présents envoient au moins
un média. Le nombre d'invités présents est demandé à l'organisateur de l'événement test, hors du
produit ; il est comparé au nombre de contributeurs distincts.

Non vérifiée avant de construire : un seul échange, avec un gérant de salle.

## Starting point
- Situation: new project
- Product type: web application — responsive (mobile, tablette, PC), avec une page invité et un espace organisateur

## Reference
None. Des applications payantes existent sur ce créneau ; leurs noms et leurs prix restent à
vérifier.

## Perimeter
### In scope (core loop)
| Feature | Complexity (1-5) | Why this score |
|---|---|---|
| 1. Compte organisateur (inscription, connexion) | 2 | Classique |
| 2. Liste des événements de l'organisateur ; création d'un événement pré-créé, non ouvert, avec un nom ; la date d'ouverture peut être fixée plus tard ; le nom reste modifiable tant que l'événement n'est pas ouvert | 2 | Formulaire + persistance + liste |
| 3. Achat de jetons : l'organisateur choisit la quantité, 1 jeton = 1 événement, rachat sans limite, solde visible ; factures fournies par le prestataire de paiement | 4 | Un paiement confirmé doit créditer le solde exactement une fois, même si la confirmation arrive en retard ou en double |
| 4. QR code de l'événement et PDF à imprimer portant le nom de l'événement, téléchargeables depuis l'espace de l'événement dès que la date d'ouverture est confirmée, pour être posés sur les tables à l'avance | 2 | Générés à partir de l'événement |
| 5. Page invité : mention RGPD avant le premier envoi, saisie du nom et du prénom, puis envoi de photos et vidéos en qualité d'origine | 4 | Fichiers de plusieurs centaines de Mo envoyés depuis un mobile, sur un réseau de salle instable, sans perte ni dégradation |
| 6. Cycle de vie de l'événement : l'organisateur choisit le fuseau horaire de l'événement, fixe une date d'ouverture (aujourd'hui ou plus tard) et la confirme, après un avertissement clair qu'il n'y aura pas de retour en arrière ; la confirmation consomme 1 jeton (impossible avec un solde à zéro) et la date et le fuseau ne sont plus modifiables ; l'événement s'ouvre automatiquement à 00:00 ce jour-là, dans son fuseau, et se ferme automatiquement 2 semaines après, à 00:00, ou plus tôt si l'organisateur le ferme manuellement ; pas de réouverture ; message clair pour les invités selon l'état (pas encore ouvert, ouvert, fermé) | 3 | Plusieurs états et transitions déclenchées par le temps ; un jeton consommé à tort ne se récupère pas |
| 7. Modération a posteriori : tout média est publié dès l'envoi ; l'organisateur peut supprimer tout média, l'invité les siens ; aucune suppression après la fermeture. Une suppression est définitive : le média sort du zip, sa place est rendue au quota, et il disparaît aussitôt de tous les écrans connectés | 2 | Deux droits de suppression, bornés par l'état |
| 8. Galerie de l'événement : liste, filtre par auteur et par type, défilement photo par photo rapide et fluide sur mobile, tablette et PC. Visible des invités tant que l'événement est ouvert ; après la fermeture, seul l'organisateur la voit, depuis son espace | 3 | Navigation fluide sur de gros volumes de médias, sur tous les écrans |
| 9. Galerie en temps réel : chaque média envoyé apparaît aussitôt chez tous les invités et l'organisateur | 5 | Des dizaines d'écrans connectés en même temps pendant toute la soirée — gardé car c'est le cœur de valeur |
| 10. Zip de tout l'événement, préparé à la fermeture, un dossier par invité (suffixé en cas d'homonymie : deux contributeurs = deux dossiers) ; téléchargé par l'organisateur | 4 | Archive de plusieurs dizaines de Go, prête sans que l'organisateur attende devant l'écran |
| 11. Suppression automatique des médias, du zip et des invités (noms, prénoms) 30 jours après la fermeture, quoi qu'il arrive ; la date de suppression est affichée dans l'espace de l'organisateur ; l'événement reste dans sa liste, marqué comme supprimé, sans rien d'autre | 2 | Une seule échéance déclenchée par le temps ; une erreur détruit des souvenirs ou garde des données trop longtemps |
| 12. Quota de 50 Go par événement : jauge pour l'organisateur, envoi refusé avec un message clair une fois plein | 2 | Un plafond vérifié à chaque envoi |
| 13. Exclusion d'un invité : depuis la galerie filtrée sur son nom, l'organisateur l'exclut tant que l'événement est ouvert ; tous ses médias sont supprimés définitivement (mêmes effets qu'à la ligne 7), il ne peut plus rien voir ni envoyer pour cet événement et voit un message clair. Le moyen de reconnaître son appareil doit résister autant que raisonnablement possible à la navigation privée ; une adresse IP ne suffit pas (Wi-Fi de salle et 4G partagent une même IP) | 4 | Reconnaître un appareil sans compte, dans le cadre du RGPD et d'ePrivacy |
| 14. E-mail à l'organisateur quand le zip est prêt, avec un lien vers son espace | 3 | Envoi par un service externe ; un e-mail perdu laisse l'organisateur sans nouvelles |

Scale: 1 trivial CRUD · 2 form + persistence + list · 3 business logic / several states · 4 integrations, payments, roles · 5 real-time, migrations, external systems. A 5 is an out-of-scope candidate — keep it only if it IS the core value.

Chronologie d'un événement : pré-création (sans date) → confirmation de la date d'ouverture
(irréversible, consomme 1 jeton ; QR code et PDF disponibles) → ouverture automatique à la date
→ fermeture (manuelle à tout moment, sinon automatique 2 semaines après ; préparation du zip, e-mail à l'organisateur ; page
invité inaccessible) → conservation (galerie visible de l'organisateur seul) → suppression automatique 30 jours
après la fermeture.

Limite assumée : sans compte invité, une personne déterminée peut contourner l'exclusion. Le but
est d'arrêter le perturbateur ordinaire.

### Out of scope
- Compilations, montages ou tris par IA
- Diaporama automatique ou mode plein écran défilant seul
- Application mobile native (iOS, Android)
- Comptes invités, connexion des invités
- Téléchargement d'un média à l'unité, par quiconque ; téléchargement par les invités
- Réouverture d'un événement fermé
- Ouverture manuelle anticipée ; modification d'une date d'ouverture confirmée
- Choix de l'heure d'ouverture par l'organisateur (ouverture à 00:00 dans le fuseau de l'événement)
- Tout autre e-mail à l'organisateur que « zip prêt »
- Abonnement (le modèle est le jeton par événement)
- Toute remise : par lot de jetons, pour les professionnels, codes promo
- Tout autre moyen de paiement que celui retenu
- Formules multiples ou options payantes (stockage au-delà de 50 Go, conservation prolongée)
- Choix de la durée de conservation par l'organisateur (fixe : 30 jours après la fermeture)
- Plusieurs organisateurs ou co-administrateurs sur un même événement ; comptes d'équipe pour les agences
- Espace distinct pour le client du professionnel (il est un invité)
- Marque blanche : personnalisation de la page, du PDF ou du domaine aux couleurs du professionnel
- Édition des médias (recadrage, filtres)
- Likes, commentaires, réactions
- Albums ou sélections, impression ou vente de tirages
- Reconnaissance faciale
- Notifications e-mail ou push aux invités
- Multilingue : français seulement au lancement
- Remboursement des jetons en libre-service (traité manuellement)
- Back-office d'administration de la plateforme

### Differentiation
- Aucune application ni compte côté invité : il scanne le QR code et envoie ses photos en deux gestes.
- Qualité d'origine des photos et vidéos.
- L'organisateur gère tout depuis une seule page : galerie, modération, exclusion, date d'ouverture, QR code, téléchargement du zip (un dossier par invité).
- Galerie en temps réel pendant l'événement.
- Modération a posteriori et exclusion d'un perturbateur.
- Paiement par jeton, 1 jeton = 1 événement, sans abonnement.
- Suppression automatique des médias après une durée fixée — argument RGPD.

## Constraints
- **Réglementaire :** RGPD — données nominatives des invités (nom, prénom), mention avant le
  premier envoi, suppression automatique, plafond de conservation. La reconnaissance d'appareil
  qui définit un invité est encadrée (RGPD, directive ePrivacy : information, voire
  consentement) ; régime exact à vérifier avant les features 5, 7 et 13.
- **Paiement :** Stripe, seul moyen de paiement ; il fournit les factures.
- **Prix :** 79 € par jeton (1 événement), sans TVA (micro-entreprise en franchise de TVA, seuil
  de 37 500 € de CA pour les services en 2026, à reconfirmer). À ajuster selon le critère de
  succès 4 et les prix des concurrents.
- **Économie :** reste estimé de 50 à 60 € par événement après cotisations sociales (21,2 % en
  BIC ou 25,6 % en BNC en 2026, classification à confirmer), frais de paiement et stockage.
  Frais fixes visés : 20 € par mois au plus.
- **Stockage :** 50 Go par événement.
- **Délai :** première mise en production (compte, événement, page invité, envoi, galerie) au
  plus tard le 2027-01-12 ; le reste suit story par story.
- **Technique :** aucune stack imposée ; décidée par `/ztp-architect`.

## Success criteria
1. Les 14 fonctionnalités du périmètre sont déployées et fonctionnent en production.
2. Première mise en production au plus tard le 2027-01-12 : compte organisateur, création
   d'événement, page invité, envoi de médias, galerie.
3. Signal de l'hypothèse : lors d'un premier événement test, au moins 40 % des invités présents
   (nombre fourni par l'organisateur) envoient au moins un média.
4. Disposition à payer : au moins 3 événements payés sur les 10 premiers organisateurs inscrits.
5. Temps gagné : sur l'événement test, aucune relance nécessaire de l'organisateur, et zip
   complet disponible moins de 24 h après la fermeture.
6. Aucun média stocké au-delà de 30 jours après la fermeture.
7. Rentabilité : au 12e mois après la première mise en production, au moins 25 événements
   payés par mois (environ 2 000 € de CA mensuel, ≥ 1 200 € net).
