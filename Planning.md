Après le MVP, le projet évolue selon les étapes suivantes :

# [DONE] MVP : Affichage d'un niveau (26/10 → 05/11)

- [x] EF-01.1 : Affichage de la grille aux dimensions du niveau (console) 
- [x] EF-01.2 : Affichage de la case de départ du robot 
- [x] EF-01.3 : Affichage des gemmes et des murs 
- [x] EF-01.4 : Affichage du titre du niveau 
- [x] EF-01.5 : Affichage des instructions autorisées 
- [x] Niveau de démonstration « Premiers pas ! » 

# [DONE] Sprint 1 : Architecture et premières classes (10/11 → 25/11)

- [x] Spécifications PRE/POST et tests unitaires sur le Wiki 
- [x] Réorganisation du code en packages (model / view / controller) 
- [x] Passage à une interface graphique Tkinter (structure header / main / footer) 
- [x] F-05 : Outil de création de niveau en console (titre, dimensions, départ, arrivée, gemmes, murs) 
- [x] F-03 : Classe Robot (avancer, tourner à gauche / à droite, ramasser une gemme) ⚠️ branches Hongkun / Robin
- [x] F-02 : Classe Program (ajouter, supprimer, déplacer une instruction) ⚠️ supprimer et déplacer ne sont plus dans le Program actuel
- [x] F-04 : is_position_valid(), report_failure(), calculate_stars() et reset() ⚠️ branche Max

# [DONE] Sprint 2 : Interface de jeu et enregistrement (27/11 → 03/12)

- [x] Passage du modèle MVC au modèle MVP (dossier presenter) 
- [x] EF-02.1 : Construction du programme par glisser-déposer des instructions 
- [x] F-05 : Choix des instructions autorisées et du nombre maximal d'instructions 
- [x] F-05 : Enregistrement des niveaux créés (fichier JSON) 
- [x] Launcher : choix d'un niveau enregistré pour lancer une partie 
- [x] Gestion des erreurs de saisie dans l'outil de création (exceptions personnalisées) 
- [x] F-03 : Classes Robot et Program intégrées au package model ⚠️ branches Hongkun / Robin
- [x] EF-04.6 : Méthode reset() de Program pour recommencer un essai ⚠️ branches Hongkun / Robin

# Sprint 3 : Exécution du programme et retours au joueur

- [ ] Fusion des branches Hongkun, Robin et Max dans `main` 
- [ ] EF-03.1 : Bouton « Exécution complète » relié à run_all() ⚠️ run_all() écrit, pas relié à l'interface
- [ ] EF-03.2 : Bouton « Pas suivant » relié à run_step_by_step() ⚠️ run_step_by_step() contient encore `pass`
- [ ] EF-03.6 : Mise en évidence du bloc en cours d'exécution 
- [ ] EF-03.7 : Interruption de l'exécution en cours 
- [ ] EF-04.1 et EF-04.2 : Détection des collisions et des sorties de grille pendant l'exécution ⚠️ is_position_valid() sur la branche Max, pas encore appelée par run_step_by_step()
- [ ] EF-04.3 et EF-04.4 : Affichage du message d'erreur et de l'étape dans l'interface ⚠️ report_failure() sur la branche Max, pas d'affichage
- [ ] EF-01.6 : Compteur d'instructions « x / max » mis à jour en direct ⚠️ le maximum est géré, pas le compteur en direct

# Sprint 4 : Résultats et progression des joueurs

- [ ] RM-02 : Attribution des étoiles en fin de niveau ⚠️ calculate_stars() sur la branche Max, pas reliée au jeu
- [ ] D-02 : Sélection du profil joueur au démarrage 
- [ ] D-02 : Enregistrement de la progression (niveaux réussis, étoiles) ⚠️ fichier `player_record.json` créé, contenu à compléter
- [ ] EF-04.5 et EF-04.6 : Modifier puis relancer son programme après un échec dans l'interface ⚠️ reset() existe, pas relié à l'interface
- [ ] EF-02.2 et EF-02.3 : Déplacer et supprimer un bloc dans l'interface 
- [ ] EF-02.5 : Configurer le nombre de répétitions d'un bloc « Répéter » ⚠️ bloc « Répéter » affiché, exécution non gérée

# Etat d'avancement global

## F-01 : Affichage du niveau
- [x] EF-01.1 Le jeu doit être affiché sur une grille respectant les dimensions du niveau (RM-01, D-01.1). 
- [x] EF-01.2 Le jeu doit afficher la case de départ (le robot) à la position de départ (D-01.2). 
- [x] EF-01.3 Le jeu doit afficher toutes les gemmes (D-01.5) et tous les murs (D-01.4) du niveau. 
- [x] EF-01.4 Le jeu doit afficher le titre du niveau. 
- [x] EF-01.5 Le jeu doit afficher uniquement les blocs d'instructions autorisées pour le niveau (RM-04, D-01.6). 
- [ ] EF-01.6 Le jeu indique via un compteur le nombre d'instructions utilisées par l'élève. ⚠️ maximum affiché, compteur pas mis à jour

## F-02 : Construction du programme
- [x] EF-02.1 Le jeu doit permettre à l'élève d'ajouter un bloc d'instruction à son programme (RM-04).  
- [ ] EF-02.2 Le jeu doit permettre à l'élève de déplacer un bloc d'instruction dans son programme. ⚠️ 
- [ ] EF-02.3 Le jeu doit permettre à l'élève de supprimer un bloc d'instruction de son programme. ⚠️ 
- [x] EF-02.4 Le jeu doit conserver l'ordre séquentiel des blocs d'instructions défini par l'élève (RM-03). ⚠️ set_instructions() sur la branche Robin
- [ ] EF-02.5 Le jeu doit permettre à l'élève de définir le nombre de répétitions si c'est un bloc d'instruction de type « Répéter » (RM-04) et de pouvoir insérer des instructions dans ce bloc. ⚠️ bloc affiché dans l'interface, pas géré à l'exécution

## F-03 : Exécution du programme
- [ ] EF-03.1 Le jeu doit permettre à l'élève de lancer l'exécution complète de son programme via un bouton « Exécution complète » (RM-03). ⚠️ run_all() écrit, dépend de run_step_by_step()
- [ ] EF-03.2 Le jeu doit permettre à l'élève d'exécuter son programme instruction par instruction via le bouton « Pas suivant » (RM-03).  run_step_by_step() vide dans Program.py
- [x] EF-03.3 Le jeu doit déplacer le robot d'une case vers l'avant lors de l'exécution d'une instruction « Avancer » (RM-03, RM-04). ⚠️ Robot.move_forward()
- [x] EF-03.4 Le jeu doit modifier l'orientation du robot vers la gauche lors de l'exécution d'une instruction « Tourner à gauche » (RM-03, RM-04). ⚠️ Robot.turn_left()
- [x] EF-03.5 Le jeu doit modifier l'orientation du robot vers la droite lors de l'exécution d'une instruction « Tourner à droite » (RM-03, RM-04). ⚠️ Robot.turn_right()
- [ ] EF-03.6 Le jeu doit montrer visuellement le bloc en cours d'exécution. 
- [ ] EF-03.7 Le jeu doit permettre d'interrompre l'exécution en cours à tout moment pour permettre à l'élève de modifier son programme. 

## F-04 : Gestion des essais et des retours au joueur
- [x] EF-04.1 Le jeu doit détecter lorsqu'une instruction provoque une collision entre le robot et un mur (D-01.4). ⚠️ is_position_valid() sur la branche Max
- [x] EF-04.2 Le jeu doit détecter lorsqu'une instruction entraîne le robot en dehors des limites de la grille (RM-01). ⚠️ is_position_valid() sur la branche Max
- [ ] EF-04.3 Le jeu doit afficher un message indiquant la cause de l'échec de l'essai. ⚠️ message construit par report_failure() (branche Max), pas affiché
- [ ] EF-04.4 Le jeu doit indiquer l'étape à laquelle l'exécution a été interrompue lorsqu'une collision ou une sortie de grille se produit. ⚠️ failed_step calculé par report_failure() (branche Max), pas affiché
- [ ] EF-04.5 Le jeu doit permettre à l'élève de modifier son programme après un essai non réussi. ⚠️ dépend de EF-02.2 et EF-02.3
- [x] EF-04.6 Le jeu doit permettre à l'élève de relancer l'exécution après avoir modifié son programme (RM-03). ⚠️ Program.reset(), pas relié à l'interface
- [x] RM-02 Attribution des étoiles selon le nombre d'instructions. ⚠️ calculate_stars() sur la branche Max, pas relié au jeu

## F-05 : Outil de création et de paramétrage des niveaux
*(Aucune EF n'est encore définie pour F-05 dans le cahier des charges : les éléments ci-dessous reprennent D-01.)*
- [x] Saisie du titre du niveau 
- [x] D-01.1 Saisie des dimensions de la grille, entre 5x5 et 10x10 (RM-01) 
- [x] D-01.2 Saisie de la position de départ du robot 
- [x] D-01.3 Saisie de la position d'arrivée 
- [x] D-01.4 Saisie des positions des murs 
- [x] D-01.5 Saisie des positions des gemmes 
- [x] D-01.6 Choix des instructions autorisées pour le niveau 
- [x] Saisie du nombre maximal d'instructions 
- [ ] Saisie du nombre d'instructions de la solution de référence (RM-02) ⚠️ attribut présent, pas demandé à la formatrice
- [x] RM-05 Refus d'une case déjà occupée exception NotAvailableCell
- [x] Enregistrement du niveau (stockage permanent, D-01) 
- [ ] Modification et suppression d'un niveau existant (D-01) 

## F-06 : Validation et test de la solution de référence d'un niveau
*(Aucune EF n'est encore définie pour F-06 dans le cahier des charges.)*
- [ ] La formatrice peut tester la solution de référence d'un niveau avant de l'enregistrer. 
- [ ] Le niveau n'est enregistré que si la solution de référence atteint l'arrivée. 