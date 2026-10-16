# Données

 D-01 | Dimensions de la grille.
> D-02 | Case de départ (le robot).
> D-03 | Murs.
> D-04 | Gemmes.
D-05 | Case d'arrivée.
D-06 | Liste des instructions autorisées.

# Fonctionnalités
## F-01 - Affichage du niveau
**Acteur(s) :** Élèves\
**Priorité :** Indispensable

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

**CA-01.3 : **Si un niveau dont la grille comporte 7 colonnes et 7 lignes lorsque l'élève ouvre le niveau alors le jeu affiche une grille de 49 cases.

CA-01.4 : Un niveau comportant un robot, une case d'arrivée, des gemmes,plusieurs murs ainsi que les boutons "pas suivant" et le bouton d'exécution complète alors tous ces éléments apparaissent aux positions définies pour ce niveau.

CA-01.5 : Lorsque l'élève ouvre un niveau, le titre du niveau est visible à l'écran.
