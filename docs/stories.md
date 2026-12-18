# User Stories — snapvent

> One story = one shippable slice, written to be executed by an agent.
> Id format: `s<number>-<short-slug>` — reused in every pipeline file and in the branch name.

Aucun code n'existe encore : la stack, la fondation et les conventions viennent de
`/ztp-architect`. Les notes pour l'agent nomment donc les contraintes et les pièges, et les
fichiers seulement quand ils sont connus. Ordre = ordre de dépendance.

Première mise en production visée (PRD, critère 2) : s01 à s09.

## Story s01-compte-organisateur — Créer un compte et se connecter
Source: docs/prd.md (feature 1)

**As a** organisateur **I want** créer un compte et me connecter **so that** je retrouve mes événements dans mon espace.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Une inscription avec un e-mail et un mot de passe valides crée le compte et ouvre l'espace organisateur.
- [ ] AC2 — Une inscription avec un e-mail déjà utilisé est refusée avec un message, sans créer de second compte.
- [ ] AC3 — Une connexion avec les bons identifiants ouvre l'espace organisateur ; des identifiants faux affichent une erreur et n'ouvrent rien.
- [ ] AC4 — Un visiteur non connecté qui ouvre une page de l'espace organisateur est renvoyé vers la connexion.
- [ ] AC5 — La déconnexion ferme la session : l'espace organisateur n'est plus accessible sans se reconnecter.

### Dependencies
Aucune.

### Agentic notes
Premier écran du produit, interface en français seulement (hors périmètre : multilingue).
Pas de compte invité : seul l'organisateur s'authentifie. Utiliser la solution d'authentification
retenue par `/ztp-architect`, jamais un mécanisme maison.

## Story s02-creer-evenement — Pré-créer un événement et voir sa liste
Source: docs/prd.md (feature 2)

**As a** organisateur **I want** pré-créer un événement avec un nom et voir la liste de mes événements **so that** je prépare mes événements à l'avance.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Créer un événement avec un nom l'ajoute à la liste de l'organisateur, à l'état « pré-créé », sans date d'ouverture.
- [ ] AC2 — Créer un événement sans nom est refusé avec un message, rien n'est enregistré.
- [ ] AC3 — La liste d'un organisateur ne montre que ses propres événements, avec leur nom et leur état.
- [ ] AC4 — Un organisateur qui ouvre l'URL de l'événement d'un autre organisateur n'y a pas accès.
- [ ] AC5 — La création ne consomme aucun jeton.
- [ ] AC6 — Tant que l'événement n'est pas ouvert, l'organisateur peut modifier son nom ; un nom vide est refusé.

### Dependencies
s01-compte-organisateur

### Agentic notes
L'état de l'événement porte tout le cycle de vie qui suit (pré-créé → date confirmée → ouvert →
fermé → supprimé) : le nommer dès maintenant, sans implémenter les transitions des stories
suivantes. Piège : l'isolation entre organisateurs (AC4) se vérifie côté serveur, pas seulement
dans l'interface.

## Story s03-acheter-jetons — Acheter des jetons
Source: docs/prd.md (feature 3)

**As a** organisateur **I want** acheter le nombre de jetons que je veux **so that** je puisse confirmer mes événements.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — L'organisateur choisit une quantité (1 ou plus) et voit le total à 79 € par jeton avant de payer.
- [ ] AC2 — Un paiement accepté crédite le solde du nombre de jetons achetés, et le solde affiché est à jour dans l'espace organisateur.
- [ ] AC3 — Un nouvel achat s'ajoute au solde existant, sans limite du nombre d'achats.
- [ ] AC4 — Une confirmation de paiement reçue deux fois ne crédite le solde qu'une seule fois.
- [ ] AC5 — Une confirmation de paiement qui arrive après le retour de l'organisateur sur le site crédite quand même le solde.
- [ ] AC6 — Un paiement refusé ou abandonné ne crédite rien et l'organisateur voit que l'achat n'a pas abouti.
- [ ] AC7 — La facture de l'achat est fournie par le prestataire de paiement et accessible à l'organisateur.

### Dependencies
s01-compte-organisateur

### Agentic notes
Risque (4) : le crédit doit se faire exactement une fois, sur la confirmation serveur du
prestataire, jamais sur la page de retour. Stripe est le seul moyen de paiement (PRD,
contraintes) ; prix 79 €, sans TVA (franchise) ; aucune remise, aucun code promo, aucun
abonnement, aucun remboursement en libre-service. Secrets Stripe dans `.env.local` uniquement.

## Story s04-confirmer-date — Fixer et confirmer la date d'ouverture
Source: docs/prd.md (feature 6)

**As a** organisateur **I want** fixer la date d'ouverture de mon événement et la confirmer **so that** il s'ouvre ce jour-là.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — L'organisateur choisit le fuseau horaire de l'événement et fixe une date d'ouverture égale à aujourd'hui ou plus tard dans ce fuseau ; une date passée est refusée avec un message.
- [ ] AC2 — Confirmer ouvre une fenêtre de confirmation qui indique que c'est irréversible et consomme 1 jeton. Annuler dans cette fenêtre ne fait rien : aucun jeton consommé, la date reste modifiable.
- [ ] AC3 — Confirmer avec un solde d'au moins 1 jeton retire 1 jeton du solde et passe l'événement à l'état « date confirmée ».
- [ ] AC4 — Confirmer avec un solde à zéro est refusé avec un message qui renvoie vers l'achat de jetons ; l'événement reste pré-créé.
- [ ] AC5 — Une fois confirmés, la date et le fuseau ne sont plus modifiables.
- [ ] AC6 — Deux confirmations du même événement reçues en même temps (double clic, deux onglets) ne consomment qu'un seul jeton.

### Dependencies
s02-creer-evenement, s03-acheter-jetons

### Agentic notes
Un jeton consommé à tort ne se récupère pas : la consommation et le changement d'état se font
ensemble ou pas du tout (AC6). Le fuseau horaire est choisi par l'organisateur pour chaque événement ;
l'ouverture et la fermeture automatiques (s05) se calculent dans ce fuseau. Hors périmètre : modifier une date confirmée, ouverture manuelle
anticipée, choix de l'heure d'ouverture.

## Story s05-cycle-ouverture — Ouverture et fermeture automatiques
Source: docs/prd.md (feature 6)

**As a** invité **I want** voir clairement si l'événement est pas encore ouvert, ouvert ou fermé **so that** je sache si je peux envoyer mes photos.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — À 00:00 le jour de la date confirmée, dans le fuseau de l'événement, l'événement passe de « date confirmée » à « ouvert » sans action de l'organisateur.
- [ ] AC2 — À 00:00 le 14e jour après la date d'ouverture (date d'ouverture + 14 jours), dans le fuseau de l'événement, un événement encore ouvert passe à « fermé » sans action de l'organisateur.
- [ ] AC3 — Une date confirmée pour aujourd'hui, après 00:00 dans le fuseau de l'événement, ouvre l'événement aussitôt.
- [ ] AC4 — Avant l'ouverture, la page invité affiche un message « pas encore ouvert » avec la date d'ouverture.
- [ ] AC5 — Pendant l'ouverture, la page invité indique que l'événement est ouvert.
- [ ] AC6 — Après la fermeture, la page invité affiche un message « fermé ».
- [ ] AC7 — Un événement fermé ne repasse jamais à « ouvert ».
- [ ] AC8 — Une fois l'événement ouvert, son nom n'est plus modifiable.

### Dependencies
s04-confirmer-date

### Agentic notes
Transitions déclenchées par le temps : elles doivent se produire même si personne n'ouvre la
page à ce moment-là, et se tester sans attendre 2 semaines (horloge injectable). Hors périmètre :
réouverture, ouverture manuelle anticipée. L'entrée invité (s07), l'envoi (s08) et la galerie
(s09) vérifient eux-mêmes l'état de l'événement : cette story ne livre que les états et leurs
messages.

## Story s06-qr-code-pdf — Télécharger le QR code et le PDF
Source: docs/prd.md (feature 4)

**As a** organisateur **I want** télécharger le QR code et un PDF à imprimer portant le nom de l'événement **so that** je les pose sur les tables avant l'événement.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Pour un événement à date confirmée, l'organisateur télécharge un QR code qui mène à la page invité de cet événement.
- [ ] AC2 — Le PDF à imprimer contient ce QR code et le nom actuel de l'événement (un nom modifié avant l'ouverture apparaît dans le PDF téléchargé ensuite).
- [ ] AC3 — Pour un événement pré-créé (date non confirmée), le QR code et le PDF ne sont pas proposés.

### Dependencies
s04-confirmer-date, s05-cycle-ouverture

### Agentic notes
L'adresse encodée doit être celle de production, stable et non devinable à partir d'un autre
événement. Hors périmètre : marque blanche (couleurs, logo ou domaine du professionnel).

## Story s07-entrer-invite — Entrer dans l'événement comme invité
Source: docs/prd.md (feature 5)

**As a** invité **I want** entrer dans l'événement avec mon nom et mon prénom, sans compte **so that** mes photos soient rattachées à moi.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — À la première visite d'un événement ouvert, la mention RGPD s'affiche avant toute saisie ou envoi.
- [ ] AC2 — Après la mention, l'invité saisit son nom et son prénom ; une saisie vide est refusée avec un message.
- [ ] AC3 — De retour sur la page depuis le même appareil, l'invité est reconnu sans ressaisir son nom.
- [ ] AC4 — Deux invités qui saisissent le même nom et le même prénom depuis deux appareils sont deux invités distincts.
- [ ] AC5 — Le même nom saisi depuis un autre appareil crée un autre invité.

### Dependencies
s05-cycle-ouverture

### Agentic notes
Un invité = un appareil reconnu + le nom et le prénom saisis (PRD). Cette identité porte la
suppression de ses médias, le filtre par auteur, son dossier dans le zip et l'exclusion.
Piège réglementaire : la reconnaissance d'appareil relève du RGPD et d'ePrivacy ; le régime
exact (information ou consentement) est à vérifier avant cette story (PRD, contraintes). Pas de
compte invité. Une adresse IP ne suffit pas à reconnaître un appareil.

## Story s08-envoyer-medias — Envoyer ses photos et vidéos
Source: docs/prd.md (feature 5)

**As a** invité **I want** envoyer mes photos et vidéos en qualité d'origine depuis mon téléphone **so that** l'organisateur les récupère sans perte.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Un invité entré dans un événement ouvert envoie une ou plusieurs photos et vidéos ; chaque fichier reçu est identique à l'original (même taille, même contenu).
- [ ] AC2 — Une vidéo de 1 Go arrive complète.
- [ ] AC3 — Une coupure réseau pendant un envoi ne produit ni fichier tronqué ni doublon ; l'invité voit quels fichiers ont échoué et peut les renvoyer.
- [ ] AC4 — Un fichier qui n'est ni une photo ni une vidéo est refusé avec un message.
- [ ] AC5 — Un média envoyé est rattaché à l'invité qui l'a envoyé et à l'événement.
- [ ] AC6 — Un envoi sur un événement qui n'est pas ouvert est refusé.

### Dependencies
s07-entrer-invite

### Agentic notes
Risque (4) : gros fichiers depuis un mobile, sur le réseau instable d'une salle ; aucune
recompression ni réduction de qualité. Le stockage des médias est choisi par `/ztp-architect`.
Le quota de 50 Go arrive en s14 : prévoir que la taille de chaque média soit connue.

## Story s09-galerie — Parcourir la galerie
Source: docs/prd.md (feature 8)

**As a** invité ou organisateur **I want** parcourir les médias de l'événement et passer de l'un à l'autre rapidement **so that** je profite des photos de tout le monde.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Pendant l'ouverture, un invité voit la liste des médias de l'événement avec leur auteur.
- [ ] AC2 — Depuis la liste, ouvrir un média l'affiche en grand ; suivant et précédent passent au média voisin, au doigt sur mobile et tablette, au clavier ou à la souris sur PC.
- [ ] AC3 — Les vidéos se lisent dans la galerie.
- [ ] AC4 — L'organisateur voit la même galerie depuis son espace pendant l'ouverture.
- [ ] AC5 — Aucun bouton ni lien ne permet de télécharger un média à l'unité.
- [ ] AC6 — Un invité ne voit jamais les médias d'un autre événement.
- [ ] AC7 — Après la fermeture, un invité ne voit plus la galerie, ni depuis la page ni par une requête directe.

### Dependencies
s08-envoyer-medias

### Agentic notes
Galerie potentiellement de plusieurs centaines de médias en qualité d'origine : ne pas charger
les originaux dans la liste. Hors périmètre : diaporama automatique, likes, commentaires,
édition, téléchargement à l'unité.

## Story s10-filtrer-galerie — Filtrer la galerie
Source: docs/prd.md (feature 8)

**As a** invité ou organisateur **I want** filtrer la galerie par auteur et par type **so that** je retrouve les photos d'une personne ou seulement les vidéos.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Filtrer sur un auteur n'affiche que les médias de cet invité.
- [ ] AC2 — Filtrer sur « photos » ou « vidéos » n'affiche que ce type.
- [ ] AC3 — Les deux filtres se combinent.
- [ ] AC4 — Deux invités homonymes apparaissent comme deux auteurs distincts dans le filtre.
- [ ] AC5 — Le défilement média par média reste limité aux médias filtrés.

### Dependencies
s09-galerie

### Agentic notes
L'auteur est l'invité de s07 (appareil + nom), pas le texte du nom : AC4.

## Story s11-galerie-direct — Voir les nouveaux médias en direct
Source: docs/prd.md (feature 9)

**As a** invité ou organisateur **I want** voir apparaître chaque nouveau média aussitôt envoyé **so that** je vive l'événement en direct.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Un média envoyé par un invité apparaît dans la galerie déjà ouverte des autres invités et de l'organisateur, sans recharger la page.
- [ ] AC2 — Un nouveau média respecte les filtres actifs : il n'apparaît pas s'il ne correspond pas au filtre.
- [ ] AC3 — Un invité ne reçoit jamais les médias d'un autre événement.
- [ ] AC4 — À la fermeture, le direct s'arrête pour les invités : plus aucun média ne leur parvient.

### Dependencies
s10-filtrer-galerie

### Agentic notes
Risque (4) : des dizaines d'écrans connectés en même temps pendant toute la soirée, sur mobile.
C'est le cœur de valeur (PRD) : envoi instantané, pas de rafraîchissement manuel ni périodique.
Le rattrapage après une coupure est dans s12, la disparition en direct d'un média supprimé
dans s13, pour garder cette story sous le 5. Peut passer à 5 selon les choix de
`/ztp-architect` : revoir la note à la recherche.

## Story s12-rattrapage-coupure — Rattraper les médias après une coupure
Source: docs/prd.md (feature 9)

**As a** invité ou organisateur **I want** retrouver les médias envoyés pendant que ma connexion était coupée **so that** je ne rate rien sur le réseau instable de la salle.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Un écran qui a perdu la connexion puis la retrouve affiche les médias envoyés pendant la coupure, sans recharger la page.
- [ ] AC2 — Après le rattrapage, aucun média n'apparaît en double.

### Dependencies
s11-galerie-direct

### Agentic notes
Coupures fréquentes en salle (Wi-Fi saturé, 4G faible) et écrans de téléphone mis en veille :
la reprise doit se faire seule, sans action de l'invité.

## Story s13-supprimer-media — Supprimer un média
Source: docs/prd.md (feature 7)

**As a** invité ou organisateur **I want** supprimer un média tant que l'événement est ouvert **so that** un contenu indésirable disparaisse.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Un invité peut supprimer ses propres médias ; il n'a aucun moyen de supprimer ceux d'un autre invité, ni dans l'interface ni par une requête directe.
- [ ] AC2 — L'organisateur peut supprimer n'importe quel média de son événement.
- [ ] AC3 — Un média supprimé disparaît aussitôt de toutes les galeries ouvertes, sans recharger la page.
- [ ] AC4 — Un média supprimé ne figure plus dans la galerie, même après rechargement.
- [ ] AC5 — Le fichier d'un média supprimé n'existe plus dans le stockage.
- [ ] AC6 — Après la fermeture, plus aucune suppression n'est possible, ni par l'invité ni par l'organisateur.

### Dependencies
s11-galerie-direct

### Agentic notes
Risque (4) : deux rôles aux droits différents (l'invité ses médias, l'organisateur tous),
vérifiés côté serveur. Suppression définitive : le fichier est réellement effacé du stockage.
Régime RGPD et ePrivacy à vérifier avant cette story (PRD, contraintes, feature 7).
La place rendue au quota est vérifiée dans s14. Le média supprimé ne doit
jamais entrer dans le zip (s17 lit l'état final). Les droits se vérifient côté serveur (AC1).
Hors périmètre : approbation avant publication (la modération est a posteriori).

## Story s14-quota-evenement — Limiter un événement à 50 Go
Source: docs/prd.md (feature 12)

**As a** organisateur **I want** voir la place utilisée par mon événement et que les envois s'arrêtent à 50 Go **so that** je sache où j'en suis.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — L'organisateur voit une jauge de la place utilisée sur 50 Go pour son événement.
- [ ] AC2 — Un envoi qui ferait dépasser 50 Go est refusé, et l'invité voit un message clair.
- [ ] AC3 — Après la suppression d'un média, la jauge baisse et la place est de nouveau disponible.

### Dependencies
s13-supprimer-media

### Agentic notes
Piège : plusieurs envois simultanés près de la limite ne doivent pas, ensemble, dépasser 50 Go.
Hors périmètre : stockage supplémentaire payant.

## Story s15-exclure-invite — Exclure un invité perturbateur
Source: docs/prd.md (feature 13)

**As a** organisateur **I want** exclure un invité depuis la galerie filtrée sur son nom **so that** un perturbateur ne puisse plus rien voir ni envoyer.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Depuis la galerie filtrée sur un invité, l'organisateur l'exclut, pendant que l'événement est ouvert.
- [ ] AC2 — Tous les médias de l'invité exclu sont supprimés définitivement, avec les mêmes effets qu'une suppression (s13).
- [ ] AC3 — L'invité exclu voit un message clair et ne peut plus voir la galerie ni envoyer, même en ressaisissant un autre nom sur le même appareil.
- [ ] AC4 — Après exclusion, rouvrir la page de l'événement dans une fenêtre de navigation privée du même navigateur affiche toujours le message d'exclusion.
- [ ] AC5 — Les autres invités qui partagent le même Wi-Fi ou la même adresse IP ne sont pas bloqués.
- [ ] AC6 — Après la fermeture, l'exclusion n'est plus proposée.

### Dependencies
s13-supprimer-media

### Agentic notes
Risque (4) : reconnaître un appareil sans compte, de façon qui résiste à la navigation privée,
dans le cadre du RGPD et d'ePrivacy (régime à vérifier avant cette story). Une adresse IP ne
suffit pas. Limite assumée (PRD) : une personne déterminée peut contourner ; le but est
d'arrêter le perturbateur ordinaire. Vérifier à la recherche que AC4 est faisable
de façon fiable ; sinon, le critère revient à l'humain avant le plan.

## Story s16-fermer-evenement — Fermer l'événement plus tôt
Source: docs/prd.md (feature 6)

**As a** organisateur **I want** fermer mon événement avant les 2 semaines **so that** les envois s'arrêtent quand je le décide.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — L'organisateur ferme un événement ouvert après un avertissement indiquant que c'est définitif.
- [ ] AC2 — Après la fermeture manuelle, l'événement est « fermé » avec les mêmes effets qu'une fermeture automatique (s05).
- [ ] AC3 — Un événement fermé ne propose plus l'action de fermeture et ne peut pas être rouvert.

### Dependencies
s05-cycle-ouverture

### Agentic notes
Une seule transition de fermeture, appelée par l'action manuelle et par l'échéance automatique :
ne pas dupliquer ce qui se passe à la fermeture (zip en s17, e-mail en s18).

## Story s17-preparer-zip — Préparer le zip de l'événement
Source: docs/prd.md (feature 10)

**As a** organisateur **I want** que tout l'événement soit préparé en un zip à la fermeture **so that** je récupère tous les médias sans attendre devant l'écran.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — À la fermeture, manuelle ou automatique, la préparation du zip démarre sans action de l'organisateur.
- [ ] AC2 — Le zip contient un dossier par invité, nommé d'après son nom et son prénom, avec tous ses médias non supprimés en qualité d'origine.
- [ ] AC3 — Deux invités homonymes ont deux dossiers distincts, différenciés par un suffixe.
- [ ] AC4 — Un média supprimé ou appartenant à un invité exclu n'est pas dans le zip.
- [ ] AC5 — Pendant la préparation, l'espace organisateur indique que le zip est en cours ; une fois prêt, il indique qu'il est prêt.
- [ ] AC6 — Une préparation interrompue reprend ou recommence sans produire un zip incomplet marqué comme prêt.

### Dependencies
s14-quota-evenement, s15-exclure-invite, s16-fermer-evenement

### Agentic notes
Risque (4) : archive pouvant atteindre plusieurs dizaines de Go, préparée en tâche de fond ;
mémoire et disque limités, durée longue. Le critère de succès 5 du PRD demande le zip complet
en moins de 24 h. Noms de dossiers : caractères accentués et interdits dans les noms de
fichiers à gérer.

## Story s18-email-zip-pret — Prévenir l'organisateur que le zip est prêt
Source: docs/prd.md (feature 14)

**As a** organisateur **I want** recevoir un e-mail quand le zip est prêt **so that** je n'aie pas à revenir vérifier.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Quand le zip passe à « prêt », un e-mail part à l'adresse du compte de l'organisateur, avec un lien vers l'espace de l'événement.
- [ ] AC2 — Un même zip ne déclenche qu'un seul e-mail, même si la préparation est relancée.
- [ ] AC3 — Un échec d'envoi de l'e-mail est retenté et ne bloque pas l'accès au zip depuis l'espace organisateur.

### Dependencies
s17-preparer-zip

### Agentic notes
Risque (4) : intégration d'un service d'envoi externe, qui peut échouer ou répondre en retard ;
un seul e-mail par zip malgré les reprises. Service choisi par `/ztp-architect` ; clés dans `.env.local`. Seul e-mail du
produit vers l'organisateur (PRD, hors périmètre : tout autre e-mail). Aucun e-mail aux invités.

## Story s19-telecharger-zip — Voir la galerie et télécharger le zip après la fermeture
Source: docs/prd.md (features 8, 10)

**As a** organisateur **I want** revoir la galerie et télécharger le zip après la fermeture **so that** je garde ou remette tous les souvenirs.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Après la fermeture, l'organisateur voit toujours la galerie de son événement depuis son espace, avec les filtres.
- [ ] AC2 — Quand le zip est prêt, l'organisateur le télécharge depuis l'espace de l'événement.
- [ ] AC3 — Seul l'organisateur de l'événement peut télécharger le zip ; toute autre personne, invité compris, en est empêchée.

### Dependencies
s17-preparer-zip

### Agentic notes
Le lien de téléchargement ne doit pas être partageable indéfiniment ni devinable. Fichier de
plusieurs dizaines de Go : le téléchargement doit pouvoir reprendre après une coupure.

## Story s20-suppression-auto — Supprimer automatiquement l'événement après 30 jours
Source: docs/prd.md (feature 11)

**As a** organisateur **I want** que les médias, le zip et les invités soient supprimés automatiquement 30 jours après la fermeture **so that** les données des invités ne soient pas gardées plus que nécessaire.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Après la fermeture, l'espace de l'événement affiche la date de suppression automatique : 30 jours après la fermeture.
- [ ] AC2 — 30 jours après la fermeture, tous les médias et le zip de l'événement sont effacés du stockage, sans action de l'organisateur.
- [ ] AC3 — Au même moment, les invités de l'événement (noms, prénoms, reconnaissance d'appareil, exclusions) sont supprimés.
- [ ] AC4 — Après la suppression, l'événement reste dans la liste de l'organisateur, marqué comme supprimé, sans galerie, sans zip ni invités.
- [ ] AC5 — Avant ces 30 jours, rien n'est supprimé, que le zip ait été téléchargé ou non.

### Dependencies
s19-telecharger-zip

### Agentic notes
Déclenchée par le temps : se teste avec une horloge injectable. Une erreur détruit des souvenirs
trop tôt ou garde des données trop longtemps (critère de succès 6 du PRD) : vérifier les deux
sens. Hors périmètre : choix de la durée par l'organisateur.
