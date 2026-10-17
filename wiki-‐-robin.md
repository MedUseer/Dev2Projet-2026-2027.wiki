# 2. Description Générale
## 2.1 vue d’ensemble du projet et de son environnement
* L'application est sur les ordinateurs de la bibliothèque qui sont sous système linux.
* La connexion n’est pas fiable.
* La sauvegarde de la progression est associée à un nom dans une liste d’élèves.
* 6 ordinateurs pour 12 enfants donc 2 par PC.

## 2.2 Profils utilisateurs (acteurs)
|Acteur|Description|
|---|---|
|Formatrice|Animatrice du club qui crée les niveaux. <br> Niveau informatique : bureautique, notions de programmation.|
|Joueurs| Enfant accueilli au club, jouant au jeu. <br> Niveau informatique : débutant. <br> lecture difficile pour certains d’entre eux.|

## 2.3 Périmètre
### Inclus : 
* Un robot
* Une grille
* Des instructions de base
### Exclus : 
* Des comptes en ligne
* Un système d'indices
* Un classement
* Des mécaniques de type "Game Over" punitives

## 2.4 Règles Métier
RM-01 : La dimensions de la grille de taille 5x5 minimum et 10x10 maximum. <br>
RM-02 : cotation du niveau en fonction du nombre d’instructions : 
* aussi court que la formatrice : 3 étoiles
* jusqu’à 2 instructions de plus : 2 étoiles
* au delà : 1 étoile <br>
RM-03 : Le robot exécute de manière séquentielle les instructions fournies. <br>
RM-04 : Les instructions disponibles sont limitées (avancer, tourner à gauche et à droite, ramasser une gemme, répéter un groupe d’instruction un nombre fixe de fois)

## 2.5 Données
### D-01 Niveaux :
D-01.1 : Dimensions de la grille. <br>
D-01.2 : Position de départ. <br>
D-01.3 : Position d’arrivée. <br>
D-01.4 : Positions des murs. <br>
D-01.5 : Positions des gemmes. <br>
D-01.6 : Liste des instructions autorisées. <br><br>
Volume : Le nombre de niveaux créés par la formatrice. <br>
Origine : Saisie dans le système. 

### D-02 Joueurs
Contenu : pseudo, avancement dans les niveaux. <br>
Volume : maximum 12 joueurs (6 ordinateurs) <br>
Origine : Saisie dans le système. <br>

|Acteur|Fonctionnalités|
|---|---|
|Joueur|EF-01, EF-02, EF-03, EF-04|