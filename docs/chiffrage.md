# Chiffrage · snapvent

## Grille

| Complexité | Jours-homme sans IA | Jours-homme avec IA | Pourquoi |
|---|---|---|---|
| 1 | 0,5 | 0,25 | CRUD simple : un écran et un enregistrement, tests compris. Avec IA, l'agent l'écrit d'une traite ; il reste la relecture et la validation du plan. |
| 2 | 1 | 0,5 | Formulaire, enregistrement et liste, avec validation et droits d'accès. Avec IA, le cycle complet (recherche → livraison) tient dans une demi-journée, revues humaines comprises. |
| 3 | 2 | 0,75 | Logique métier et plusieurs états (transitions dans le temps, règles croisées) : il faut écrire et tester chaque transition. Avec IA, le code va vite ; le temps humain part dans la validation des critères et la revue des cas limites. |
| 4 | 4 | 1,5 | Intégration externe, paiement, rôles, gros fichiers ou temps réel : documentation à lire, comptes et clés à configurer, cas d'échec à reproduire. Avec IA, ces parties restent lentes (configuration, essais réels, corrections après revue) : le gain est plus faible qu'en 1 à 3. |
| 5 | Interdite : à découper avant de chiffrer (règle de Zero to Prod) | — | — |

Forfaits : aucun.
Écart toléré au recalcul : 15 % · assez de marge pour une ou deux différences de lecture, mais une story à 4 mal notée (4 j d'écart sur ~50) se voit.

## Stories

| Story | Complexité | Jours-homme sans IA | Jours-homme avec IA |
|---|---|---|---|
| Fondation | hors grille | 6 | 2 |
| s01-compte-organisateur | 2 | 1 | 0,5 |
| s02-creer-evenement | 2 | 1 | 0,5 |
| s03-acheter-jetons | 4 | 4 | 1,5 |
| s04-confirmer-date | 3 | 2 | 0,75 |
| s05-cycle-ouverture | 3 | 2 | 0,75 |
| s06-qr-code-pdf | 2 | 1 | 0,5 |
| s07-entrer-invite | 3 | 2 | 0,75 |
| s08-envoyer-medias | 4 | 4 | 1,5 |
| s09-galerie | 2 | 1 | 0,5 |
| s10-filtrer-galerie | 2 | 1 | 0,5 |
| s11-galerie-direct | 4 | 4 | 1,5 |
| s12-rattrapage-coupure | 3 | 2 | 0,75 |
| s13-supprimer-media | 4 | 4 | 1,5 |
| s14-quota-evenement | 3 | 2 | 0,75 |
| s15-exclure-invite | 4 | 4 | 1,5 |
| s16-fermer-evenement | 2 | 1 | 0,5 |
| s17-preparer-zip | 4 | 4 | 1,5 |
| s18-email-zip-pret | 4 | 4 | 1,5 |
| s19-telecharger-zip | 2 | 1 | 0,5 |
| s20-suppression-auto | 3 | 2 | 0,75 |
| Total | 20 stories + fondation | 53 | 20,5 |

Détail des totaux :
- Sans IA : fondation 6 + 7 stories à 2 (7 × 1 = 7) + 6 stories à 3 (6 × 2 = 12) + 7 stories à 4 (7 × 4 = 28) = 53 j.
- Avec IA : fondation 2 + 7 × 0,5 = 3,5 + 6 × 0,75 = 4,5 + 7 × 1,5 = 10,5 = 20,5 j.

Fondation (hors grille) : stack, authentification, base de données, stockage des médias, CI,
environnements et déploiement, design system. 6 j sans IA pour un dev solo qui monte tout ;
2 j avec IA, car `/ztp-architect` et `/ztp-design-system` en produisent la plus grande partie
et le temps humain va aux choix et aux comptes à créer.

TJM : 500 €. Bornes : 20,5 j × 500 € = 10 250 € (avec IA) · 53 j × 500 € = 26 500 € (sans IA).

Prix client : 26 500 € au forfait (53 j sans IA × 500 €) · chiffrage classique : le prix suit
les jours-homme qu'un dev solo passerait sans IA ; le temps réel avec IA (20,5 j, 10 250 €) sert
au planning. L'écart, 16 250 €, est la marge.

Recalcul à l'aveugle (jours-homme sans IA) : 47 j pour les 20 stories, soit 53 j avec la
fondation (hors grille, non recalculée) · écart : 0 % (47 j contre 47 j sur les stories),
sous le seuil de 15 %.
