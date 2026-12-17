# Relecture du PRD — snapvent

- Relecteur : sous-agent en contexte neuf, lecture seule, grille et prompt de la leçon CP-02
- PRD relu : commit dd2de19 · décisions : le membre

## Grille (avant correction)
8 cases cochées sur 11. Manquaient : problème (pratique actuelle et coût), critères de succès
mesurables, aucun « comment ».

## Points

| # | Case | Point | Décision |
|---|---|---|---|
| 1 | Problème | La pratique actuelle n'est pas nommée, alors que le signal la compare à un « album partagé » | **Corrigé** : comparaison retirée ; canaux actuels et coût notés « à vérifier, non chiffré ». Refusé en partie : pas d'interview d'organisateurs avant les stories |
| 2 | Briques / rôles | Spectateurs et contributeurs non séparés, droits non écrits | **Corrigé** : fusion en « Invité » ; matrice rôle → droits (organisateur, invité, invité exclu) |
| 3 | Cohérence | Accès des invités après la fermeture non défini | **Corrigé** : page invité inaccessible après la fermeture ; l'organisateur seul voit la galerie depuis son espace |
| 4 | Hypothèse | Dénominateur « invités présents » inconnu ; comparaison non mesurée | **Corrigé** : nombre d'invités fourni par l'organisateur de l'événement test, hors produit ; comparaison retirée |
| 5 | Complexité | Temps réel noté 4 contre l'échelle ; exclusion sous-évaluée | **Corrigé** : feature 9 → 5 (cœur de valeur) ; feature 13 → 4 |
| 6 | Volume de stories | Diaporama non décrit | **Corrigé** : pas de diaporama ; galerie photo par photo à défilement rapide (feature 8) ; diaporama automatique hors périmètre. Le seuil de stories sera vérifié par `/ztp-stories` |
| 7 | Cohérence | Rôle des dates saisies à la création | **Corrigé** : dates facultatives ; confirmation irréversible de la date d'ouverture, qui consomme le jeton ; ouverture automatique à la date ou manuelle plus tôt ; fermeture manuelle ou automatique à la date de fermeture, 2 semaines max |
| 8 | Règle métier | Réouverture et événements jamais ouverts | **Corrigé** : pas de réouverture (hors périmètre) ; un événement pré-créé reste fermé tant qu'il n'est pas ouvert |
| 9 | Cohérence | Modération après fermeture rendrait le zip périmé | **Corrigé** : aucune suppression ni exclusion après la fermeture |
| 10 | Règle métier | Homonymes dans le zip et le filtre | **Corrigé** : deux contributeurs = deux dossiers, suffixés en cas d'homonymie |
| 11 | Contraintes | Pas d'information RGPD côté invité | **Corrigé** : mention RGPD avant le premier envoi (feature 5) ; vérification ePrivacy préalable à la feature 13 |
| 12 | Critères de succès | « Quelques jours » non mesurable ; critère 1 = livraison | **Corrigé** : date cible 2027-01-12. **Refusé** pour le critère 1 : le template de la méthode exige le périmètre livré en production dans les critères de succès |
| 13 | Hors périmètre | Suppression par l'invité, téléchargement unitaire, factures non classés | **Corrigé** : l'invité supprime ses propres médias (in scope) ; aucun téléchargement unitaire ni téléchargement invité (hors périmètre) ; factures fournies par Stripe |
| 14 | Aucun comment | Justifications de score techniques | **Corrigé** : reformulées en risques métier. Stripe reste, choix du brief |
| 15 | Contraintes | Prix du jeton non défini | **Corrigé** : 79 € sans TVA ; économie estimée ; critère 7 (≥ 25 événements/mois). Choix d'hébergement et de stockage laissés à `/ztp-architect`. Toute remise hors périmètre |

## Seconde relecture

Sous-agent en contexte neuf. Grille 12/12 ; points 1 à 15 vérifiés, le 10 à moitié corrigé
(filtre par auteur), repris au point 16.

| # | Case | Point | Décision |
|---|---|---|---|
| 16 | Rôles | « Contributeur » non défini ; homonymes non traités dans le filtre | **Corrigé** : un invité = un appareil reconnu + nom et prénom ; homonymes distingués partout |
| 17 | Chronologie | Date de fermeture, point de départ des 2 semaines | **Corrigé**, en simplifiant : une seule date, ouverture automatique, fermeture automatique 2 semaines après ou manuelle plus tôt ; plus d'ouverture manuelle ; avertissement d'irréversibilité ; QR code disponible dès la confirmation |
| 18 | Conservation | Moment du choix, valeur par défaut | **Corrigé** : 2 semaines par défaut, raccourcissable, jamais allongée |
| 19 | Suppression | Effets d'une suppression | **Corrigé** : définitive, place rendue au quota, retrait immédiat des écrans |
| 20 | Hors périmètre | E-mails à l'organisateur | **Corrigé** : e-mail « zip prêt » dans le périmètre (feature 14) ; tout autre e-mail hors périmètre |
| 21 | Jetons | Date confirmée repoussable ? | **Corrigé** : non modifiable |
| 22 | Critères de succès | Critère 7 sans échéance | **Corrigé** : au 12e mois après la première mise en production |
| — | Contraintes | ePrivacy limité à la feature 13 | **Corrigé** : étendu aux features 5, 7 et 13 |

Remarque non bloquante : le brief a été commité après le PRD alors qu'il se dit écrit avant.
