# Revue des stories — snapvent

> J'ai relu `docs/stories.md` avec un regard neuf, en le comparant à `docs/prd.md`. Chaque problème est classé : critique, majeur ou mineur.

Sources relues : `docs/prd.md` et `docs/stories.md`, au commit b9ac063 sur `main`. Aucun intent n'est lié : c'est le découpage initial, et chaque story cite le PRD comme source.

## Couverture du périmètre
| Fonctionnalité du PRD | Couverte par | OK ? |
|---|---|---|
| 1. Compte organisateur | s01 | ✅ |
| 2. Liste des événements, pré-création avec un nom, nom modifiable jusqu'à l'ouverture | s02 (AC1–AC7) | ✅ |
| 3. Achat de jetons, solde visible, factures | s03 | ✅ |
| 4. QR code et PDF dès la date confirmée | s05 | ✅ |
| 5. Page invité : mention RGPD, nom et prénom, envoi en qualité d'origine | s07, s08 | ✅ |
| 6. Cycle de vie : fuseau, date, confirmation irréversible, jeton, ouverture et fermeture auto, fermeture manuelle, messages aux invités | s04, s06, s16 | ✅ (voir les remarques sur s06) |
| 7. Modération a posteriori, suppression définitive (sortie du zip, place rendue au quota, disparition en direct) | s13, s14 AC3, s17 AC4 | ✅ |
| 8. Galerie : liste, filtres, défilement ; visible des invités seulement tant que l'événement est ouvert, de l'organisateur après la fermeture | s09, s10, s19 AC1 | ⚠️ La règle « l'invité ne voit plus la galerie après la fermeture » n'est vérifiable dans aucune story qui construit la galerie (voir finding 1) |
| 9. Galerie en temps réel | s11, s12, s13 AC3 | ✅ |
| 10. Zip préparé à la fermeture, un dossier par invité, téléchargé par l'organisateur | s17, s19 | ✅ |
| 11. Suppression automatique à 30 jours, date affichée, événement gardé dans la liste et marqué « supprimé » | s20, s19 AC4 | ✅ |
| 12. Quota de 50 Go, jauge, refus d'envoi | s14 | ✅ |
| 13. Exclusion d'un invité | s15 | ✅ |
| 14. E-mail « zip prêt » | s18 | ✅ |

- [x] Chaque fonctionnalité du tableau « In scope (core loop) » est livrée par au moins une story
- [x] Intents liés : sans objet (découpage initial, aucun intent)

## Périmètre
- [x] Aucune exclusion du PRD n'est modifiée (aucun intent requis)
- [x] Aucune story ne sort du périmètre. J'ai vérifié : remboursement, remise, abonnement, heure d'ouverture, ouverture anticipée, réouverture, autre e-mail, téléchargement à l'unité, marque blanche, diaporama. Tous sont exclus explicitement ou absents.

## Qualité des stories
- [x] Chaque story est une tranche livrable de bout en bout, aucune n'est une couche technique
- [ ] Chaque critère d'acceptation peut devenir un test. s06 AC4 et AC5 ne peuvent pas l'être au moment où s06 est livrée (finding 1).
- [x] Les notes pour l'agent sont présentes et utiles
- [x] La complexité est notée. Il n'y a aucun 5 : la fonctionnalité 9, notée 5 dans le PRD, est découpée en s11, s12 et une partie de s13. Chaque 4 (s03, s08, s11, s13, s15, s17, s18) indique son risque.

## La liste dans son ensemble
- [ ] Ordre de dépendance exécutable : il n'y a pas de cycle, mais il y a une référence en avant dans s06 (finding 1). s02 AC7 en contient une légère (finding 3).
- [x] Les identifiants sont bien formés (`s<number>-<slug>`), uniques et stables (s01 à s20)
- [ ] Pas de chevauchement : il y en a un léger entre s13 AC4 et s14 AC3 (finding 4)

## Findings
1. **majeur — s06-cycle-ouverture.** Référence en avant. AC4 (« la page invité permet d'entrer dans l'événement ») dépend de l'entrée invité, livrée par s07. AC5 (« ne donne accès ni à la galerie ni à l'envoi ») dépend de la galerie et de l'envoi, livrés par s08 et s09. Au moment de s06, ces tests passeraient sans rien vérifier.
   - Côté envoi, s08 AC6 reprend la règle.
   - Côté galerie, aucune story ne reprend la règle du PRD (fonctionnalité 8 et tableau des rôles) : l'invité ne voit plus la galerie après la fermeture. s09 AC1 ne parle que de « pendant l'ouverture ». La règle n'est donc vérifiée nulle part dans la couche qui la porte.
   - Correction attendue : ajouter à s09 un critère du type « après la fermeture, un invité ne peut plus voir la galerie, même par une requête directe ». Il pourrait aussi couvrir l'arrêt du flux en direct de s11. Ramener ensuite s06 AC4 et AC5 à ce que s06 livre : les messages d'état.
2. **mineur — s06-cycle-ouverture AC1.** Le PRD autorise une date d'ouverture « aujourd'hui ». Si la confirmation a lieu après 00:00 ce jour-là, l'échéance de 00:00 est déjà passée. Aucun critère ne dit que l'événement s'ouvre alors immédiatement. Un déclenchement planifié à 00:00 pourrait le manquer. Il faudrait ajouter un critère explicite.
3. **mineur — s02-creer-evenement AC7.** « Une fois l'événement ouvert, son nom n'est plus modifiable » : l'état « ouvert » n'est atteignable qu'à partir de s06. Ce n'est acceptable que si le test pose cet état directement. Une précision dans les notes suffirait, sinon il faut déplacer le critère dans s06.
4. **mineur — s13-supprimer-media AC4 et s14-quota-evenement AC3.** Les deux revendiquent la même règle : le volume ou la jauge baisse après une suppression. La notion de quota n'existe qu'à partir de s14. Il faudrait garder la règle à un seul endroit.
5. **mineur — s13-supprimer-media.** Les contraintes du PRD demandent de vérifier le régime RGPD et ePrivacy avant les fonctionnalités 5, 7 et 13. s07 et s15 le rappellent dans leurs notes, mais pas s13 (fonctionnalité 7). La note est manquante.
6. **mineur — s15-exclure-invite AC4.** Le critère exige sans réserve que l'exclusion résiste à la navigation privée, alors que le PRD dit « autant que raisonnablement possible ». La note prévoit de renvoyer la question à l'humain si ce n'est pas faisable. C'est cohérent, mais le critère est plus strict que sa source. Il faudrait aligner le texte sur le PRD ou garder l'escalade telle quelle, en connaissance de cause.

## Verdict
Les stories sont prêtes, puisqu'il n'y a aucun critique. Je recommande quand même de corriger le finding 1 avant `/ztp-architect` : une règle d'accès du PRD resterait sinon sans test.

Max severity: major
Stories ready: yes
