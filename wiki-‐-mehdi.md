# Données

D-01 | Dimensions de la grille.
D-02 | Case de départ (le robot).
D-03 | Murs.
D-04 | Gemmes.
D-05 | Case d'arrivée.
D-06 | Liste des instructions autorisées.

# Fonctionnalités
## F-01 - Affichage du niveau
**Acteur(s) :** Élèves\
**Priorité :** Indispensable

Description : 

Cette fonctionnalité permet à l'élève, lorsqu'il démarre le niveau, de visualiser l'ensemble des éléments graphiques et interactifs de ce niveau. Cela comprend la grille aux dimensions configurées (RM-01), la position de départ du robot, la case d'arrivée, les murs, les gemmes ainsi que les instructions autorisées pour l'élève (RM-04). 

### Exigences fonctionnelles :

1. **EF-01.1 :** Le jeu doit être affiché sur une grille respectant les dimensions du niveau (RM-01, D-01.1).

1. **EF-01.2 :** Le jeu doit afficher la case de départ (le robot) à la position de départ (D-01.2).

1. **EF-01.3 :** Le jeu doit afficher toutes les gemmes (D-01.5) et tous les murs (D-01.4) du niveau.

1. **EF-01.4 :** Le jeu doit afficher le titre du niveau.

1. **EF-01.5 :** Le jeu doit afficher uniquement les blocs d'instructions autorisées pour le niveau (RM-04, D-01.6).

1. **EF-01.6 :** Le jeu indique via un compteur le nombre d'instruction utilisée par l'élève.

### Critères d'acceptation :


* **CA-01.1 :** Lorsque l'élève ouvre un jeu , un niveau autorisant que certaines instructions (RM-04) par exemple : avancer,tourner à gauche et tourner à droite alors seuls ces blocs d'instructions peuvent être utiliser et sont proposée parmi les instructions disponibles.

* **CA-01.2 :** Lorsque un élève réalise un programme contenant que trois instructions et que le programme à une limite de par exemple 10 instructions maximum alors un compteur affiche 3 / 10 instructions.

* **CA-01.3 :**Si un niveau dont la grille comporte 7 colonnes et 7 lignes (RM-01) lorsque l'élève ouvre le niveau alors le jeu affiche une grille de 49 cases.

* **CA-01.4 :**Un niveau comportant un robot (D-01.2), une case d'arrivée (D-01.3), des gemmes (D-01.5), plusieurs murs (D-01.4) ainsi que le bouton « pas suivant » et le bouton d'exécution complète (RM-03) fait apparaître tous ces éléments aux positions définies pour ce niveau.

* **CA-01.5 : **Lorsque l'élève ouvre un niveau, le titre du niveau est visible à l'écran.

F-02 — Construction du programme

Acteur(s) : Élèves
Priorité : Indispensable

Description : 

Cette fonctionnalité permet à l’élève d’assembler, organiser et modifier sa suite d’instruction nécessaire aux déplacements du robot sur la grille ( son programme). L’interface permet à l’élève de construire son programme via des blocs d’instructions (RM-04), il pourra les ajouter, supprimer, les déplacer et configurer les répétitions au besoin et ce dans la limite des règles imposée par le niveau. 


Exigences fonctionnelles

EF-02.1 : Le jeu doit permettre à l'élève de pouvoir ajouter un bloc d'instruction à son programme (RM-04).

EF-02.2 : Le jeu doit permettre à l'élève de déplacer un bloc d'instruction dans son programme.

EF-02.3 : Le jeu doit permettre à l'élève de supprimer un bloc d'instruction de son programme.

EF-02.4 : Le jeu doit conserver l'ordre séquentiel des blocs d'instructions défini par l'élève (RM-03).

EF-02.5 : Le jeu doit permettre à l'élève de définir le nombre de répétitions si c'est un bloc d'instruction de type « Répéter » (RM-04) et de pouvoir insérer des instructions dans ce bloc.

Critères d'acceptation

CA-02.1 : Dans un niveau autorisant les instructions Avancer, Tourner à gauche et Tourner à droite (RM-04), lorsque l'élève ajoute les blocs Avancer, Tourner à droite et Avancer, les trois blocs d'instructions apparaissent dans cet ordre dans son programme (RM-03).

CA-02.2 : Dans un niveau ou il y a trois blocs d'instructions, lorsque l'élève supprime le deuxième bloc, alors celui-ci disparaît du programme et les deux autres blocs conservent leur position.

CA-02.3 : Si un niveau autorise le bloc « Répéter » (RM-04), lorsque l'élève configure une répétition de 3 et que ce bloc contient deux instructions « Avancer », le programme répète 3 fois la séquence des 2 instructions « Avancer ».

CA-02.4 : Si un élève clique sur une instruction non disponible pour le niveau , l'instruction cliquer sera bloquer et donc l'élève ne pourra pas l'utiliser.



F-03 — Exécution du programme

Acteur(s) : Élèves
Priorité : Indispensable
Description  : 

Cette fonctionnalité permet à l’élève de lancer son programme afin d’observer les déplacements du robot sur la grille. Le jeu permet deux modes de lecture du programme, soit continue soit pas à pas (RM-03). Le bloc qui est joué est visuellement mis en avant, qui sera synchronisé avec les mouvements du robot. Ce qui permet à l’élève d’ajuster son programme, si nécessaire, en fonction du résultat

Exigences fonctionnelles

EF-03.1 : Le jeu doit permettre à l'élève de lancer l'exécution complète de son programme via un bouton « Exécution complète » (RM-03).

EF-03.2 : Le jeu doit permettre à l'élève d'exécuter son programme instruction par instruction via le bouton « Pas suivant » (RM-03).

EF-03.3 : Le jeu doit déplacer le robot d'une case vers l'avant lors de l'exécution d'une instruction « Avancer » (RM-03, RM-04).

EF-03.4 :  Le jeu doit modifier l'orientation du robot vers la gauche lors de l'exécution d'une instruction « Tourner à gauche » (RM-03, RM-04).

EF-03.5 :  Le jeu doit modifier l'orientation du robot vers la droite lors de l'exécution d'une instruction « Tourner à droite » (RM-03, RM-04).

EF-03.6 : Le jeu doit montrer visuellement le bloc en cours d'exécution.

EF-03.7 : Le jeu doit permettre à l'élève de pouvoir modifier un bloc d'instruction à une étape précisé.

Critères d'acceptation

CA-03.1 : Si le robot est orienté vers le haut et que le programme contient une instruction « Avancer » (RM-04), lorsque l'élève lance l'exécution via le bouton « Pas suivant » (RM-03), le robot se déplace d'une case vers le haut.

CA-03.2 : Pour un robot orienté vers le haut, lorsque l'élève exécute l'instruction « Tourner à droite » (RM-04), le robot reste sur la même case et s'oriente vers la droite.

CA-03.3 : Pour un programme contenant trois instructions, lorsque l'élève utilise le bouton « Pas suivant » (RM-03) trois fois, une seule instruction est exécutée à chaque pression et les trois instructions sont complétées après la troisième pression.

CA-03.4 : Si un programme ne contient aucune instruction (programme vide), lorsque l'élève tente de lancer son exécution (RM-03), aucun déplacement du robot n'est effectué.
 

F-04 — Gestion des essais et des retours au joueur

Acteur(s) : Élèves
Priorité : Indispensable
Description : 

Cette fonctionnalité garantit un accompagnement pédagogique bienveillant lors des erreurs de l’élève. Si une collision est détectée ou que le robot sort de la grille (RM-01), le jeu interrompt l'exécution du programme sans sanction culpabilisante et fournit un message explicatif à l’élève de l’erreur afin que l’élève se corrige lui-même. 

Exigences fonctionnelles

EF-04.1 : Le jeu doit détecter lorsqu'une instruction provoque une collision entre le robot et un mur (D-01.4).

EF-04.2 : Le jeu doit détecter lorsqu'une instruction entraîne le robot en dehors des limites de la grille (RM-01).

EF-04.3 : Le jeu doit afficher un message indiquant la cause de l'échec de l'essai.

EF-04.4 : Le jeu doit indiquer l'étape à laquelle l'exécution a été interrompue lorsqu'une collision ou une sortie de grille se produit.

EF-04.5 : Le jeu doit permettre à l'élève de modifier son programme après un essai non réussi.

EF-04.6 : Le jeu doit permettre à l'élève de relancer l'exécution après avoir modifié son programme (RM-03).

Critères d'acceptation

CA-04.1 :Si le robot est situé devant un mur (D-01.4) et que l'élève exécute une instruction « Avancer » (RM-04) entraînant une collision, l'exécution s'arrête et un message indique par exemple : « Le robot s'est cogné dans un mur à l'étape 4 », permettant à l'élève de modifier ses blocs d'instructions et de corriger l'essai.

CA-04.2 : Lorsqu'un robot situé sur le bord de la grille (RM-01) et orienté vers l'extérieur exécute une instruction « Avancer » (RM-04), l'exécution s'arrête et un message indique que le robot a tenté de sortir de la grille en précisant qu'il faut modifier l'instruction à l'étape 5 par exemple.

CA-04.3 : Lorsqu'un programme provoque une collision, si l'élève supprime le bloc responsable et relance son programme (RM-03), le jeu exécute le programme modifié.

