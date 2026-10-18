# >>> final - wiki déposer ici votre partie final pour ensuite je puissent faire la mise en page !!! <<<

***

# Informations sur le document
* **Titre :** Cahier des charges - Jeux de programmation pour enfant entre 8 et 12 ans
* **Auteurs :** Groupe 2TL2-1 -> Mehdi(MedUseer),Hongkun(Dambo6),Robin(RobinCh),Maxime(maximebauduin2301-tech)
* **Date de validation par le client :** En attente de la validation de la version 1.0 par le responsable du club

| Version | Date | Modification |
| ------ | ------ | ------ |
| 1.0 | 17/10/2026 | Première version, après l’entretien avec le responsable |

## Conventions d’identification

| Élément| Format| Exemple|
| ------ | ------ | ------ |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx  | D-02 |
| Fonctionnalité  | F-xx  | F-03 |
| Exigence fonctionnelle  | EF-xx.y  | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |


# 1. Contexte
## 1.1. Présentation du client / de l'entreprise
* **Client** : Hélène Vandamme, responsable du « Club des Petits Codeurs » situé à la bibliothèque des Tilleuls.
* **Contexte métier et enjeux** : Le club accueille chaque mercredi après-midi douze enfants âgés de 8 à 12 ans pour leur enseigner les bases de la programmation de manière ludo-pédagogique. Actuellement, les activités se font sans ordinateur (sur grille en papier avec un robot dessiné). Cette méthode traditionnelle est très formatrice mais chronophage, et le nombre d'essais par séance est limité.

## 1.2. Présentation du projet
* **Problématique** : L'apprentissage papier actuel limite les essais des enfants en raison du temps de préparation et de correction manuelle.
* **Grandes lignes du projet** : Développement d'un jeu pédagogique sur ordinateur reproduisant la mécanique de la grille et du robot, incluant un outil de création de niveaux intégré pour la formatrice.

## 1.3. Objectifs du projet
* **Résolution concrète** : Permettre aux enfants de multiples tentatives et de tester leurs programmes informatiques rapidement et de manière autonome.
* **Plus-value** : Offrir à la formatrice un outil de création et de validation de niveaux sur mesure pour s'adapter au rythme de chaque enfant.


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

# 3. Fonctionnalité

## 3.2 Exigences non fonctionnelles 

| Code | Exigences |
|:---:|---|
| **ENF-01** | L'interface de jeu doit être spécialement conçue pour un public d'enfants âgés de 8 à 12 ans, s'appuyant sur de grands éléments cliquables, des pictogrammes explicites (flèches de direction, couleurs distinctes) et une quantité de texte très limitée pour ne pas bloquer les enfants ayant un niveau de lecture fragile. |
| **ENF-02** | Le robot exécute de manière séquentielle les instructions fournies (RM-03), à la lettre et sans aucune correction automatique. L'enfant doit pouvoir observer l'exécution pas-à-pas ou continue pour identifier et comprendre ses erreurs par lui-même. |
| **ENF-03** | L'interface bannit tout ton culpabilisant, tout score négatif, tout classement inter-élèves et tout écran de défaite de type « Game over » ou « Perdu ». En cas d'obstacle ou d'oubli, le système affiche un message explicatif neutre (ex. « Le robot s'est cogné dans un mur à l'étape 4 »). |
| **ENF-04** | L'interface doit permettre d'assembler et de modifier un programme immédiatement (via des blocs d'instructions), sans nécessiter de formation préalable pour les élèves au niveau informatique débutant. |
| **ENF-05** | L'interface de jeu doit réagir immédiatement aux interactions de l'utilisateur et le niveau doit se charger rapidement. |
| **ENF-06** | L'application doit fonctionner de manière 100 % autonome et hors-ligne, sans aucune dépendance à une connexion Internet, afin de répondre aux contraintes d'instabilité du réseau de la bibliothèque. |
| **ENF-07** | S'agissant d'un public mineur, aucune donnée personnelle en dehors de l'identifiant joueur (D-02) ne doit être collectée, et aucun système de compte en ligne ne doit être utilisé. |
| **ENF-08** | L'application doit s'exécuter de façon stable sous le système d'exploitation Linux équipant le parc d'ordinateurs de la bibliothèque. |
| **ENF-09** | L'intégralité de l'interface et des messages de retour doit être rédigée en français. |

---

# 4. Contrainte

### Jeu d'instructions & Règles d'exécution

- Le jeu d'instructions disponible est strictly limité aux blocs autorisés pour le niveau joué (D-01.6 / D-06), parmi : avancer, tourner à gauche, tourner à droite, ramasser une gemme et répéter un groupe d'instructions un nombre fixe de fois (RM-04).

- Les répétitions s'effectuent sur un nombre de tours fixe (ex. 3 ou 5 fois) (RM-04), sans condition d'arrêt (type « tant que ») ni possibilité d'imbriquer une boucle dans une autre.

### Grille & Positionnement

- La grille de jeu respecte des dimensions paramétrées allant de 5×5 au minimum à 10×10 au maximum (RM-01 / D-01.1 / D-01).
- Les cases de la grille sont exclusives : une même case ne peut cumuler plusieurs objets parmi la position de départ (D-01.2 / D-02), la position d'arrivée (D-01.3 / D-05), les murs (D-01.4 / D-03) et les gemmes (D-01.5 / D-04).
- La case de départ (D-01.2), l'orientation initiale du robot et la case d'arrivée (D-01.3) sont fixes pour le niveau et non modifiables par le joueur pendant la résolution.

### Commandes de contrôle du robot

- L'interface doit obligatoirement proposer deux modes de lancement : le bouton **exécution complète** (exécution continue) et le bouton **Pas suivant** (exécution étape par étape).
- Un sélecteur de vitesse d'exécution doit permettre de régler le rythme de déplacement visuel du robot sur la grille.

### Évaluation du programme

- Le niveau impose un nombre maximal d'instructions autorisées (taille maximale du programme).
- L'attribution des étoiles (1 à 3) est calculée automatiquement selon le nombre d'instructions utilisées par rapport à la solution de référence (RM-02) :
  - **3 étoiles** : programme aussi court que la solution de référence (RM-02).
  - **2 étoiles** : jusqu'à 2 instructions de plus (RM-02).
  - **1 étoile** : au-delà de 2 instructions supplémentaires (RM-02).
- Aucun classement inter-élèves n'est conservé ou affiché.

### Environnement & Déploiement

- Application exécutée en local sur un parc de 6 ordinateurs sous Linux installés dans la bibliothèque pour accueillir 12 enfants (travail par binôme de 2 élèves par PC).
- Aucun système de compte en ligne ni de mot de passe n'est requis ; la sauvegarde de la progression est associée à la sélection d'un pseudo/nom dans une liste locale (D-02).


# 5. Livrables et planning

## 5.1. Livrables

| ID | Livrable |
|---|---|
| L-01 | Le jeu, accessible via un fichier, avec le niveau du MVP jouable du début à la fin. |
| L-02 | Le niveau du MVP (grille, positions du robot, de la gemme et de l'arrivée), qui a été validé par la cliente. |
| L-03 | Le code source sur GitHub, avec un README qui explique comment lancer le jeu. |

## 5.2. Échéances

| Date | Échéance |
|---|---|
| 18/10 | Remise du cahier des charges |
| 19/10 au 22/10| Maquette de l'écran de jeu, schéma UML(use case,diagramme de classe)|
| 26/10 au 02/11 | Développement des F-01 à F-04 |
| 02/11 au 03/11 | Test unitaires : on teste chaque critère d'acceptation |
| 04/11 | Corrections des anomalies bloquantes et majeures, mise en ligne |
| 05/11 | Livraison du MVP et démo |
...


## 5.3. Organisation du travail

Chaque fonctionnalité à un responsable :

| Fonctionnalité | Responsable |
|---|---|
| F-01 Affichage du niveau | ...|
| F-02 Composer son programme | ...|
| F-03 Exécuter son programme | ...|
| F-04 Gestion des essais et recommencer | ...|
