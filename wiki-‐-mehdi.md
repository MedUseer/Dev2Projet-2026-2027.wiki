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

Cette fonctionnalité permet à l’élève, lorsqu’il démarre le niveau, de visualiser l’ensemble des éléments graphiques et interactifs de ce niveau. Cela comprend, la grille aux dimensions configurées, la position de départ du robot, la case d’arrivée, les murs, les gemmes ainsi que les instructions et les instructions autorisés par l’élève. 

### Exigences fonctionnelles :

1. **EF-01.1 :** Le jeu doit être afficher sur une grille respectant les dimensions du niveau.

1. **EF-01.2 :** Le jeu doit afficher la case de départ (le robot) à la position de départ.

1. **EF-01.3 :** Le jeu doit afficher tout les gemmes,murs, dans le niveau.

1. **EF-01.4 :** Le jeu doit afficher le titre du niveau.

1. **EF-01.5 :** Le jeu doit afficher uniquement les blocs d'instructions autorisées pour le niveau.

1. **EF-01.6 :** Le jeu indique via un compteur le nombre d'instruction utilisée par l'élève.

### Critères d'acceptation :


* **CA-01.1 :** Lorsque l'élève ouvre un jeu , un niveau autorisant que certaines instructions par exemple : avancer,tourner à gauche et tourner à droite alors seuls ces blocs d'instructions peuvent être utiliser et sont proposée parmi les instructions disponibles.

* **CA-01.2 :** Lorsque un élève réalise un programme contenant que trois instructions et que le programme à une limite de par exemple 10 instructions maximum alors un compteur affiche 3 / 10 instructions.

* **CA-01.3 :**Si un niveau dont la grille comporte 7 colonnes et 7 lignes lorsque l'élève ouvre le niveau alors le jeu affiche une grille de 49 cases.

* **CA-01.4 :**Un niveau comportant un robot, une case d'arrivée, des gemmes,plusieurs murs ainsi que les boutons "pas suivant" et le bouton d'exécution complète alors tous ces éléments apparaissent aux positions définies pour ce niveau.

* **CA-01.5 : **Lorsque l'élève ouvre un niveau, le titre du niveau est visible à l'écran.

F-02 — Construction du programme

Acteur(s) : Élèves
Priorité : Indispensable

Description : 

Cette fonctionnalité permet à l’élève d’assembler, organiser et modifier sa suite d’instruction nécessaire aux déplacements du robot sur la grille ( son programme). L’interface permet à l’élève de construire son programme via des blocs d’instructions, il pourra les ajouter, supprimer, les déplacer et configurer les répétitions au besoin et ce dans la limite des règles imposée par le niveau. 


Exigences fonctionnelles

EF-02.1 : Le jeu doit permettre à l'élève de pouvoir ajouter un bloc d'instruction à son programme.

EF-02.2 : Le jeu doit permettre à l'élève de déplacer un bloc d'instruction dans son programme.

EF-02.3 : Le jeu doit permettre à l'élève de supprimer un bloc d'instruction de son programme.

EF-02.4 : Le jeu doit conserver l'ordre des blocs d'instructions défini par l'élève.

EF-02.5 : Le jeu doit permettre à l'élève de définir le nombre de répétitions si c'est un bloc d'instruction de type "Répéter" et de pouvoir insérer des instructions dans ce bloc.

Critères d'acceptation

CA-02.1 : Si un niveau autorisant les instructions Avancer,Tourner à gauche et Tourner à droite , lorsque l'élève ajoute les blocs Avancer, Tourner à droite et Avancer, alors les trois blocs d'instructions apparaissent dans cet ordre dans son programme.

CA-02.2 : Dans un niveau ou il y a trois blocs d'instructions, lorsque l'élève supprime le deuxième bloc, alors celui-ci disparaît du programme et les deux autres blocs conservent leur position.

CA-02.3 : Si un niveau autorisent le bloc "Répéter", lorsque l'élève configure une répétition de trois et que ce bloc  contient deux instructions "Avancer", alors le programme répéte 3 fois 2 l'instruction "Avancer".

CA-02.4 : SI un élève clique sur une instruction non disponible pour le niveau , l'instruction cliquer sera bloquer et donc l'élève ne pourra pas l'utiliser.



F-03 — Exécution du programme

Acteur(s) : Élèves
Priorité : Indispensable
Description  : 

Cette fonctionnalité permet à l’élève de lancer son programme afin d’observer les déplacements du robot sur la grille. Le jeu permet deux modes de lecture du programme, soit continue soit pas à pas. Le bloc qui est joué est visuellement mis en avant, qui sera synchronisé avec les mouvements du robot. Ce qui permet à l’élève d’ajuster son programme, si nécessaire, en fonction du résultat

Exigences fonctionnelles

EF-03.1 : Le jeu doit permettre à l'élève de lancer l'exécution complète de son programme via un bouton "éxecution complète".

EF-03.2 : Le jeu doit permettre à l'élève d'exécuter son programme instruction par instruction via le bouton "Pas suivant".

EF-03.3 : Le jeu doit déplacer le robot d'une case vers l'avant lors de l'exécution d'une instruction "Avancer".

EF-03.4 : Le jeu doit modifier l'orientation du robot vers la gauche lors de l'exécution d'une instruction "Tourner à gauche".

EF-03.5 : Le jeu doit modifier l'orientation du robot vers la droite lors de l'exécution d'une instruction "Tourner à droite".

EF-03.6 : Le jeu doit montrer visuellement le bloc en cours d'exécution.

EF-03.7 : Le jeu doit permettre à l'élève de pouvoir modifier un bloc d'instruction à une étape précisé.

Critères d'acceptation

CA-03.1 : Si le robot est orienté vers le haut et un programme contenant une instruction "Avancer" lorsque l'élève lance l'exécution via le bouton "pas suivant" alors le robot se déplace d'une case vers le haut.

CA-03.2 : Un robot orientée vers le haut lorsque l'élève exécute l'instruction par exemple "Tourner à droite" alors le robot reste sur la même case et s'oriente vers la droite.

CA-03.3 : Si par exemple un programme contenant trois instructions lorsque l'élève utilise le bouton "Pas suivant" trois fois, alors une seule instruction est exécutée à chaque pression et les trois instructions ont été exécutées après la troisième pression.

CA-03.4 : Si un programme ne contient aucune instruction donc un programme vide, lorsque l'élève tente de lancer son exécution alors aucun déplacement du robot n'est effectué.
 

F-04 — Gestion des essais et des retours au joueur

Acteur(s) : Élèves
Priorité : Indispensable
Description : 

Cette fonctionnalité garantit un accompagnement pédagogique bienveillant lors des erreurs de l’élève. Si une collision est détectée ou que le robot sort de la grille, le jeu interrompt l'exécution du programme sans sanction culpabilisante et fournit un message explicatif à l’élève de l’erreur afin que l’élève se corrige lui-même. 

Exigences fonctionnelles

EF-04.1 : Le jeu doit détecter lorsqu'une instruction provoque une collision entre le robot et un mur.

EF-04.2 : Le jeu doit détecter lorsqu'une instruction entraîne le robot en dehors des limites de la grille.

EF-04.3 : Le jeu doit afficher un message indiquant la cause de l'échec de l'essai.

EF-04.4 : Le jeu doit indiquer l'étape à laquelle l'exécution a été interrompue lorsqu'une collision ou une sortie de grille se produit.

EF-04.5 : Le jeu doit permettre à l'élève de modifier son programme après un essai non réussi.

EF-04.6 : Le jeu doit permettre à l'élève de relancer l'exécution après avoir modifié son programme.

Critères d'acceptation

CA-04.1 : Si un robot est situé devant un mur lorsque l'élève exécute une instruction de type "Avancer" et donc cela entraîne une collision alors l'exécution s'arrête et un message indique que par exemple : le robot s'est cogné dans un mur à l’étape 4 ainsi l'élève pourra venir modifier ses bloc d'instruction et corrige l'essai.

CA-04.2 : Un robot qui est situé sur le bord de la grille et orienté vers l'extérieur lorsque l'élève exécute une instruction par exemple "Avancer" alors l'exécution s'arrête et un message indique que le robot a tenté de sortir de la grille et précisent qu'il faut modifier l'instruction à l'étape 5 par exemple.

CA-04.3 : Si un programme provoquent une collision lorsque l'élève supprime le bloc responsable et relance son programme alors le jeu exécute le programme modifié.

