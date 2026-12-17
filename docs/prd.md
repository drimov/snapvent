# PRD — snapvent

## Idea validation
### Problem
Lors d'un événement (mariage, anniversaire, soirée), les photos et vidéos sont prises par un
prestataire et par de nombreux invités avec leur téléphone. L'organisateur (le couple, la
personne qui fête, ou le professionnel qui gère l'événement) doit ensuite récupérer tous ces
fichiers auprès de chacun. Aujourd'hui, chaque personne doit les lui envoyer elle-même ; les
moyens exacts utilisés ne sont pas encore connus.

Ce que ça coûte : beaucoup de temps pour récupérer et trier, des médias perdus, et une qualité
dégradée par les canaux d'envoi.

### Target users
- **Organisateur** — un particulier (couple, anniversaire, soirée) ou un professionnel (wedding
  planner, gérant de salle). Il crée et nomme l'événement, l'ouvre et le ferme, modère, et
  récupère l'ensemble des médias (pour lui ou pour le remettre à son client).
- **Contributeurs** — les invités et les photographes prestataires présents, qui déposent photos
  et vidéos pendant que l'événement est ouvert, sans compte.
- **Spectateurs** — le client et les personnes présentes, qui voient la galerie en direct.

Contexte d'usage : surtout sur mobile pendant l'événement, mais aussi tablette et PC.

### Hypothesis to verify
Sans application ni compte, les invités partagent davantage leurs photos et vidéos.

Signal : lors d'un premier événement test, au moins 40 % des invités présents envoient au moins
un média — à comparer avec un album partagé, qui fait probablement nettement moins.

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
| 2. Liste des événements de l'organisateur ; création d'un événement pré-créé, non ouvert (nom, dates, durée de conservation) | 2 | Formulaire + persistance + liste |
| 3. Achat de jetons via Stripe : l'organisateur choisit la quantité, 1 jeton = 1 événement, rachat sans limite, solde visible ; un jeton est consommé à l'ouverture de l'événement, ouverture impossible avec un solde à zéro | 4 | Intégration de paiement, webhooks, cohérence du solde |
| 4. QR code de l'événement et PDF à imprimer, téléchargeables depuis l'espace de l'événement | 2 | Générés à partir de l'événement |
| 5. Page invité : saisie du nom et du prénom au premier envoi, puis envoi de photos et vidéos en qualité d'origine | 4 | Gros fichiers, vidéo, stockage objet |
| 6. Ouverture et fermeture par l'organisateur, avec un message clair pour les invités selon l'état ; fermeture automatique au plus tard 2 semaines après l'ouverture | 3 | Plusieurs états, tâche planifiée |
| 7. Modération a posteriori : tout média est publié dès l'envoi ; l'organisateur peut en supprimer | 2 | Une suppression |
| 8. Galerie partagée (invités, client, organisateur) : liste, filtre par auteur et par type, carrousel fluide une photo à la fois | 3 | Liste + filtres + carrousel soigné sur mobile |
| 9. Galerie et diaporama en temps réel : chaque média envoyé apparaît aussitôt chez tous | 4 | Push du serveur vers les écrans connectés — c'est le cœur de valeur |
| 10. Zip de tout l'événement, généré à la fermeture, un dossier par invité ; téléchargé par l'organisateur | 4 | Archive volumineuse, générée en asynchrone, une seule fois |
| 11. Suppression automatique des médias et du zip : à la fin de la conservation si le zip a été téléchargé au moins une fois ; sinon repoussée, avec un avertissement dans l'espace de l'organisateur, jusqu'à un plafond absolu de 30 jours après la fermeture, où elle a lieu quoi qu'il arrive | 3 | Tâches planifiées, plusieurs cas |
| 12. Quota de 50 Go par événement : jauge pour l'organisateur, envoi refusé avec un message clair une fois plein | 2 | Compteur + contrôle à l'envoi |
| 13. Exclusion d'un contributeur : depuis la galerie filtrée sur son nom, l'organisateur l'exclut ; tous ses médias sont retirés, il ne peut plus rien envoyer à cet événement et voit un message clair. Le moyen d'identification doit résister autant que raisonnablement possible à la navigation privée ; une adresse IP ne suffit pas (Wi-Fi de salle et 4G partagent une même IP) | 3 | États + identification d'appareil sans compte |

Scale: 1 trivial CRUD · 2 form + persistence + list · 3 business logic / several states · 4 integrations, payments, roles · 5 real-time, migrations, external systems. A 5 is an out-of-scope candidate — keep it only if it IS the core value.

Chronologie d'un événement : pré-création → ouverture (consomme 1 jeton) → fermeture (manuelle,
ou automatique au plus tard 2 semaines après l'ouverture ; génération du zip) → conservation
(durée choisie par l'organisateur, 2 semaines maximum après la fermeture) → suppression
automatique (règle de la ligne 11).

Limite assumée : sans compte invité, une personne déterminée peut contourner l'exclusion. Le but
est d'arrêter le perturbateur ordinaire.

### Out of scope
- Compilations, montages ou tris par IA
- Application mobile native (iOS, Android)
- Comptes invités, connexion des invités
- Abonnement (le modèle est le jeton par événement)
- Formules multiples ou options payantes (stockage au-delà de 50 Go, conservation prolongée)
- Plusieurs organisateurs ou co-administrateurs sur un même événement ; comptes d'équipe pour les agences
- Espace distinct pour le client du professionnel (il utilise la galerie partagée)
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
- L'organisateur gère tout depuis une seule page : galerie, modération, ouverture et fermeture, QR code, téléchargement du zip (un dossier par invité).
- Galerie et diaporama en temps réel pendant l'événement.
- Modération a posteriori et exclusion d'un perturbateur.
- Paiement par jeton, 1 jeton = 1 événement, sans abonnement.
- Suppression automatique des médias après une durée fixée — argument RGPD.

## Constraints
- **Réglementaire :** RGPD — données nominatives des invités (nom, prénom), suppression
  automatique, plafond de conservation. L'identification d'appareil utilisée pour l'exclusion
  est encadrée (RGPD, directive ePrivacy : information, voire consentement) ; régime exact à
  vérifier.
- **Paiement :** Stripe.
- **Stockage :** 50 Go par événement.
- **Budget :** le prix du jeton est calculé à partir du coût de stockage, du coût de sortie du
  zip et de la marge visée ; montant à définir.
- **Délai :** une première mise en production sous quelques jours (compte, événement, page
  invité, envoi, galerie) ; le reste suit story par story.
- **Technique :** aucune stack imposée ; décidée par `/ztp-architect`.

## Success criteria
1. Les 13 fonctionnalités du périmètre sont déployées et fonctionnent en production, chaque
   story ayant passé sa review et son test de fumée.
2. Première mise en production sous quelques jours : compte organisateur, création d'événement,
   page invité, envoi de médias, galerie.
3. Signal de l'hypothèse : lors d'un premier événement test, au moins 40 % des invités présents
   envoient au moins un média.
4. Temps gagné : sur cet événement test, aucune relance nécessaire de l'organisateur, et zip
   complet disponible moins de 24 h après la fermeture.
5. Disposition à payer : au moins 3 événements payés sur les 10 premiers organisateurs inscrits.
6. Aucun média stocké au-delà du plafond de 30 jours après la fermeture.
