# Revue des stories — snapvent

> Revue à froid de `docs/stories.md` par rapport à `docs/prd.md`. Chaque problème est classé : critical / major / minor.

Sources relues : `docs/prd.md` et `docs/stories.md` au commit `d9376f9` sur `main`. Aucun intent n'est lié, car c'est le découpage initial et toutes les stories ont pour source le PRD. Grille utilisée : `templates/stories-review-checklist.md`. Comme demandé, je n'ai pas lu `docs/reviews/`.

## Couverture du périmètre
| Fonctionnalité du PRD | Couverte par | OK ? |
|---|---|---|
| 1. Compte organisateur | s01 | ✅ |
| 2. Liste des événements, pré-création, nom modifiable avant l'ouverture | s02 (AC6), s05 (AC8 : nom figé à l'ouverture) | ✅ |
| 3. Achat de jetons, solde, factures, crédit exactement une fois | s03 | ✅ |
| 4. QR code et PDF dès la confirmation de la date | s06 | ✅ |
| 5. Page invité : mention RGPD, nom et prénom, envoi en qualité d'origine | s07, s08 | ✅ |
| 6. Cycle de vie : fuseau, confirmation irréversible avec 1 jeton, ouverture et fermeture auto, fermeture manuelle, pas de réouverture, messages aux invités | s04, s05, s16 | ✅ |
| 7. Modération a posteriori et ses effets (zip, quota, disparition en direct) | s13 (AC3 direct), s14 (AC3 quota), s17 (AC4 zip) | ✅ |
| 8. Galerie : liste, filtres, défilement, visibilité selon l'état | s09, s10, s19 (AC1 après la fermeture) | ✅ |
| 9. Galerie en temps réel | s11, s12 (la disparition en direct est dans s13) | ✅ |
| 10. Zip un dossier par invité, homonymes suffixés, téléchargé par l'organisateur | s17, s19 | ✅ |
| 11. Suppression auto à J+30, date affichée, événement marqué supprimé | s20 | ✅ |
| 12. Quota de 50 Go, jauge, refus clair | s14 | ✅ |
| 13. Exclusion d'un invité (galerie filtrée, médias supprimés, navigation privée, pas de blocage par IP) | s15 | ✅ |
| 14. E-mail « zip prêt » | s18 | ✅ |

Tableau des rôles du PRD :
- Organisateur sans envoi : respecté.
- Aucun téléchargement à l'unité : s09 AC5.
- Invité exclu sans rien voir ni envoyer : s15 AC3.
- Identité invité = appareil + nom : s07 AC3 à AC5, s10 AC4, s17 AC3.

Le décompte des contributeurs du critère de succès 3 n'est pas dans le tableau du périmètre. Il reste mesurable avec le filtre par auteur (s10). Pas de constat.

- [x] Chaque fonctionnalité du tableau « In scope (core loop) » est livrée par au moins une story
- [x] Chaque intent lié est accepté et couvert ; sans objet (aucun intent lié)

## Périmètre
- [x] Aucune exclusion du PRD n'est modifiée ; sans objet, aucun intent
- [x] Aucune story ne dépasse le périmètre. J'ai vérifié en particulier :
  - pas d'autre e-mail que « zip prêt » ;
  - aucun e-mail aux invités ;
  - pas de réouverture ;
  - pas d'ouverture anticipée ;
  - pas de remise ;
  - pas de stockage payant ;
  - pas de marque blanche ;
  - pas de téléchargement à l'unité.

## Qualité des stories
- [x] Chaque story est une tranche livrable de bout en bout, pas une couche technique.
- [x] Chaque critère d'acceptation peut devenir un test. Les transitions dans le temps (s05, s20) sont testables avec l'horloge injectable prévue dans les notes.
- [x] Les notes agentiques sont présentes et utiles. Elles signalent les pièges RGPD et ePrivacy, l'idempotence et l'isolation côté serveur.
- [x] La complexité est notée et aucune story n'est à 5. La feature 9, notée 5 dans le PRD, est découpée en s11, s12 et s13 (AC3). Chaque story à 4 (s03, s08, s11, s13, s15, s17, s18) indique son risque.

## La liste dans son ensemble
- [x] Les dépendances sont exécutables dans l'ordre : pas de cycle, pas de référence en avant. Les mentions de stories plus tardives dans les notes (s05, s08, s11, s13) sont des renvois et ne supposent pas de travail déjà fait.
- [x] Les ids s01 à s20 sont bien formés (`s<number>-<slug>`), uniques et stables.
- [x] Aucun chevauchement réel. s05 AC7 et s16 AC3 testent tous deux la non-réouverture, mais par deux chemins distincts (fermeture auto et fermeture manuelle).

## Constats
- **minor — s15-exclure-invite.** AC2 demande « les mêmes effets qu'une suppression ». Selon la feature 7 du PRD, ces effets incluent la place rendue au quota, livrée par s14. Pourtant s15 ne déclare que s13 comme dépendance. L'ordre de la liste rend quand même l'exécution possible, mais la dépendance déclarée est incomplète : ajouter s14.
- **minor — s19-telecharger-zip.** La story regroupe deux choses :
  - la galerie de l'organisateur après la fermeture (AC1), qui ne dépend que de s05 et s10 ;
  - le téléchargement du zip (AC2 et AC3), qui dépend de s17.

  Conséquence : tout événement fermé entre la première mise en production (s01 à s09) et la livraison de s19 sort de la vue de l'organisateur. Envisager de séparer AC1, ou de le noter comme risque de séquencement.
- **minor — s09-galerie.** Deux points :
  - le « rapide et fluide sur de gros volumes » de la feature 8 du PRD n'est porté que par la note agentique, et la complexité est de 2 contre 3 dans le PRD ;
  - la note ne signale pas le piège du lecteur vidéo natif, dont le contrôle de téléchargement contredirait AC5 (« aucun téléchargement à l'unité »).

## Verdict
Max severity: minor
Stories ready: yes
