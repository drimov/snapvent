# Revue des stories — snapvent

> Revue à froid de `docs/stories.md` par rapport à `docs/prd.md`. Aucune intention liée : c'est le découpage initial. Chaque problème est classé critique, majeur ou mineur.

Sources relues : `docs/prd.md` et `docs/stories.md`, au commit `0b5b88d` sur `main`. Aucune intention n'est liée et aucune source n'était inaccessible. `docs/reviews/` n'a pas été lu.

## Couverture du périmètre
| Fonctionnalité du PRD | Couverte par | OK ? |
|---|---|---|
| 1. Compte organisateur | s01 | ✅ |
| 2. Liste et pré-création, nom modifiable avant l'ouverture | s02, et s06 AC8 pour le verrouillage du nom | ✅ |
| 3. Achat de jetons, solde, factures | s03 | ✅ |
| 4. QR code et PDF dès la date confirmée | s05 | ✅ (voir constat 1) |
| 5. Page invité : mention RGPD, nom et prénom, envoi en qualité d'origine | s07, s08 | ✅ |
| 6. Cycle de vie : fuseau, confirmation irréversible, 1 jeton, ouverture et fermeture auto, fermeture manuelle, pas de réouverture, messages | s04, s06, s16 | ✅ |
| 7. Modération a posteriori : suppression définitive, sortie du zip, quota rendu, disparition en direct | s13, s14 AC3, s17 AC4 | ✅ |
| 8. Galerie : liste, filtres, défilement, visibilité selon l'état et le rôle | s09, s10, s19 AC1 | ✅ |
| 9. Galerie en temps réel | s11, s12, s13 AC3 | ✅ |
| 10. Zip, un dossier par invité, suffixe en cas d'homonymie, téléchargé par l'organisateur | s17, s19 | ✅ |
| 11. Suppression automatique après 30 jours, date affichée, événement marqué supprimé | s20, s19 AC4 | ✅ |
| 12. Quota de 50 Go, jauge, refus d'envoi | s14 | ✅ |
| 13. Exclusion d'un invité | s15 | ✅ |
| 14. E-mail « zip prêt » | s18 | ✅ |

- [x] Chaque fonctionnalité du tableau « In scope (core loop) » du PRD est livrée par au moins une story.
- [x] Intentions liées : aucune pour ce découpage initial.

## Périmètre
- [x] Aucune exclusion du PRD n'est modifiée. Les notes rappellent ce qui est hors périmètre : choix de l'heure, réouverture, ouverture anticipée, remises, marque blanche, téléchargement à l'unité, autres e-mails.
- [x] Aucune story ne dépasse le périmètre. La reprise du téléchargement en s19 est une contrainte d'implémentation, pas une fonctionnalité ajoutée.

## Qualité des stories
- [x] Chaque story est une tranche livrable de bout en bout, sans couche technique déguisée.
- [x] Chaque critère d'acceptation peut devenir un test. Deux réserves mineures (constats 4 et 5).
- [x] Les notes pour l'agent sont présentes et utiles : risques, pièges, rappels RGPD et ePrivacy avant s07, s13 et s15.
- [x] La complexité est notée partout. La fonctionnalité 9, notée 5 dans le PRD, est découpée en s11 (4), s12 (3) et s13 AC3. Chaque 4 (s03, s08, s11, s13, s15, s17, s18) énonce son risque.

## La liste dans son ensemble
- [ ] Ordre des dépendances : aucun cycle, mais une référence en avant (constat 1).
- [x] Identifiants `s01` à `s20` bien formés, uniques et séquentiels.
- [x] Pas de chevauchement réel. Les découpages s11/s12/s13 et s13/s14/s17 sont explicites et renvoient l'un à l'autre. Une réserve mineure sur s19 (constat 3).

## Constats
1. **Majeur — s05-qr-code-pdf : référence en avant.** AC1 exige un QR code « qui mène à la page invité de cet événement ». Or la page invité n'apparaît qu'en s06 (AC4 à AC6), et s05 ne dépend que de s04 et passe avant s06. Si s05 est livrée seule, le QR code mène en production vers une page qui n'existe pas, et AC1 ne peut pas être vérifié tel qu'il est écrit. Deux corrections possibles : ajouter s06 aux dépendances de s05 et la placer après s06, ou reformuler AC1 pour dire que le QR code encode l'adresse de la page invité de l'événement.
2. **Mineur — s15-exclure-invite, AC4.** Le PRD demande une résistance à la navigation privée « autant que raisonnablement possible ». AC4 en fait une obligation absolue : la page « affiche toujours le message d'exclusion ». La note prévoit bien de renvoyer le critère à l'humain s'il est infaisable, mais le critère reste plus strict que la source.
3. **Mineur — s19-telecharger-zip.** La story regroupe deux choses : la galerie de l'organisateur après la fermeture (AC1) et le téléchargement du zip (AC2, AC3). AC4 affiche une date de suppression automatique alors que cette suppression n'est livrée qu'en s20. Livrée seule, s19 annonce donc un comportement pas encore en place. Ce point est acceptable, mais AC4 serait plus juste dans s20, ou avec s20 en production avant s19.
4. **Mineur — s06-cycle-ouverture, AC2.** « 2 semaines après l'ouverture, à 00:00 » est ambigu quand l'ouverture a eu lieu en cours de journée (AC3). Il faudrait préciser que l'échéance part de la date d'ouverture (date + 14 jours, 00:00 dans le fuseau) et non de l'instant d'ouverture.
5. **Mineur — s13-supprimer-media.** Le PRD dit qu'une suppression est définitive, mais l'effacement réel du fichier dans le stockage n'apparaît que dans les notes. Aucun critère ne le teste : AC4 ne vérifie que la galerie.
6. **Mineur — s03-acheter-jetons.** Le rachat sans limite (fonctionnalité 3) n'a pas de critère explicite. Il manque un critère du type « un second achat s'ajoute au solde existant ».

## Verdict
Aucune fonctionnalité du périmètre n'est oubliée, rien ne déborde des exclusions et aucune 5 n'est restée entière. Le constat 1 est à corriger dans `docs/stories.md` avant de lancer `/ztp-research` sur s05. Il ne bloque pas les autres stories.

Max severity: major
Stories ready: yes
