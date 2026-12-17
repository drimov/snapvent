# Brief — snapvent

Besoin brut, écrit avant le PRD. Le cadrage validé est dans `docs/prd.md`.

## L'idée

Un SaaS pour les événements : mariage, anniversaire, soirée. L'organisateur crée un événement et
achète une formule via Stripe. Il imprime un QR code, par exemple en PDF. Les invités scannent le
QR code et peuvent ensuite envoyer leurs photos et vidéos sur une page dédiée à cet événement.

L'organisateur voit la galerie, la filtre, ouvre et ferme l'événement, et télécharge le zip à la
fin. Les médias sont supprimés après une durée définie.

Le but est aussi de pouvoir filtrer par personne qui a pris les photos, pour s'y retrouver.

## Le problème

En général, l'organisateur passe par un prestataire photo, et en plus beaucoup d'invités prennent
des photos et des vidéos avec leur téléphone. Tout le monde doit ensuite tout envoyer au couple,
ou à la personne qui gère l'événement. Je ne sais pas encore précisément comment ils récupèrent
les photos aujourd'hui.

Ce que ça coûte : beaucoup de temps pour récupérer et trier, des médias perdus, une qualité
dégradée.

## Pour qui

- Des particuliers, mais aussi des professionnels, par exemple un wedding planner : il crée
  l'événement sur la plateforme et le gère, tous les photographes y déposent leurs photos, puis il
  récupère le tout et le remet à son client.
- Le client et les personnes présentes voient au moment T les images et les vidéos prises pendant
  l'événement.
- Utilisé surtout sur mobile, mais aussi sur tablette et PC.

## Comment ça se passe

- Le professionnel ou l'organisateur choisit le nom de l'événement, et quand il l'ouvre et le
  ferme.
- Pendant toute la période d'ouverture, tout le monde peut envoyer des photos et des vidéos, avec
  un message clair quand l'événement est ouvert et quand il est fermé.
- Une période d'environ 2 semaines, soit fermeture automatique, soit le temps pour le prestataire
  de récupérer ce qui ne l'a pas encore été.
- Il télécharge un dossier compressé avec toutes les photos et vidéos, un dossier par invité.
- Les invités donnent leur nom et prénom : plusieurs personnes peuvent avoir le même prénom.
- L'organisateur modère en supprimant des fichiers, sans avoir à approuver chaque photo : avec 100
  personnes, on ne peut pas attendre qu'il valide tout.
- Il doit pouvoir exclure un perturbateur qui poste des photos hors du cadre de l'événement.
- Achat sous forme de jetons, rachetables sans limite : l'organisateur choisit le nombre, 1 jeton
  = 1 événement, consommé à l'ouverture. Par exemple 50 Go d'espace par événement pour commencer.
- En option, plus tard : utiliser l'IA pour créer des compilations de photos de l'événement.

## Ce que snapvent apporte

- Aucune appli ni compte côté invité : il scanne le QR code et envoie ses photos en deux gestes.
- Qualité d'origine des photos et vidéos.
- Tout au même endroit pour l'organisateur, téléchargeable en un zip.
- Modération des médias.
- Diaporama en direct pendant la soirée, en temps réel.
- Paiement par événement, sans abonnement.
- Suppression automatique des médias après une durée fixée, un argument RGPD.

Il existe déjà des applications payantes sur ce créneau. Je ne connais pas leurs noms ni leurs
prix actuels avec certitude.

## Hypothèses possibles

1. **La participation des invités** : sans appli ni compte, plus d'invités partagent leurs photos.
2. **Le temps gagné par l'organisateur** : il récupère tous les médias sans relancer personne.
3. **La disposition à payer** : des organisateurs paient pour ne plus perdre les photos de leurs
   invités.

Rien n'est encore vérifié : j'en ai parlé avec un gérant de salle, pas plus.
