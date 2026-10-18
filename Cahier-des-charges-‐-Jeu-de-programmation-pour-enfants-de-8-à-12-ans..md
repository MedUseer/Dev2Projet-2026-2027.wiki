###  Informations sur le document
* **Titre :** Cahier des charges - Jeux de programmation pour enfant entre 8 et 12 ans
* **Auteurs :** Groupe 2TL2-1 -> Mehdi(MedUseer),Hongkun(Dambo6),Robin(RobinCh),Maxime(maximebauduin2301-tech)
* **Date de validation par le client :** En attente de la validation de la version 1.0 par le responsable du club
> **Note sur l'utilisation de l'IA :** l'IA a été utilisé uniquement pour la formulation et la correction des phrases.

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

## 2.5 Données :
### D-01 Niveaux :
**D-01.1 :** Dimensions de la grille.<br>

**D-01.2 :** Position de départ. <br>

**D-01.3 :** Position d’arrivée. <br>

**D-01.4 :** Positions des murs. <br>

**D-01.5 :** Positions des gemmes. <br>

**D-01.6 :** Liste des instructions autorisées. <br>

**Volume :** Le nombre de niveaux créés par la formatrice. <br>
**Origine :** Saisie dans le système. 

### D-02 Joueurs :
* **Contenu :** pseudo, avancement dans les niveaux. <br>
* **Volume :**  maximum 12 joueurs (6 ordinateurs) <br>
* **Origine :** Saisie dans le système. <br>

|Acteur|Fonctionnalités|
|---|---|
|Joueur|EF-01, EF-02, EF-03, EF-04|

# 3. Fonctionnalité

# 3.1 Fonctionnalités

---

## F-01 — Affichage du niveau

| | |
|---|---|
| **Auteur** | Hongkun |
| **Acteur(s)** | Élèves |
| **Priorité** | Indispensable |

### Description

Cette fonctionnalité permet à l'élève, lorsqu'il démarre le niveau, de visualiser l'ensemble des éléments graphiques et interactifs de ce niveau. Cela comprend la grille aux dimensions configurées (RM-01), la position de départ du robot, la case d'arrivée, les murs, les gemmes ainsi que les instructions autorisées pour l'élève (RM-04).

### Exigences fonctionnelles

| ID | Exigence |
|---|---|
| **EF-01.1** | Le jeu doit être affiché sur une grille respectant les dimensions du niveau (RM-01, D-01.1). |
| **EF-01.2** | Le jeu doit afficher la case de départ (le robot) à la position de départ (D-01.2). |
| **EF-01.3** | Le jeu doit afficher toutes les gemmes (D-01.5) et tous les murs (D-01.4) du niveau. |
| **EF-01.4** | Le jeu doit afficher le titre du niveau. |
| **EF-01.5** | Le jeu doit afficher uniquement les blocs d'instructions autorisées pour le niveau (RM-04, D-01.6). |
| **EF-01.6** | Le jeu indique via un compteur le nombre d'instructions utilisées par l'élève. |

### Critères d'acceptation

- **CA-01.1 :** Lorsque l'élève ouvre un jeu avec un niveau n'autorisant que certaines instructions (RM-04), par exemple : avancer, tourner à gauche et tourner à droite, alors seuls ces blocs d'instructions peuvent être utilisés et sont proposés parmi les instructions disponibles.
- **CA-01.2 :** Lorsqu'un élève réalise un programme contenant trois instructions et que le programme a une limite de, par exemple, 10 instructions maximum, alors un compteur affiche « 3 / 10 instructions ».
- **CA-01.3 :** Si la grille d'un niveau comporte 7 colonnes et 7 lignes (RM-01), lorsque l'élève ouvre le niveau, alors le jeu affiche une grille de 49 cases.
- **CA-01.4 :** Un niveau comportant un robot (D-01.2), une case d'arrivée (D-01.3), des gemmes (D-01.5), plusieurs murs (D-01.4) ainsi que le bouton « Pas suivant » et le bouton d'exécution complète (RM-03) fait apparaître tous ces éléments aux positions définies pour ce niveau.
- **CA-01.5 :** Lorsque l'élève ouvre un niveau, le titre du niveau est visible à l'écran.

---

## F-02 — Construction du programme

| | |
|---|---|
| **Auteur** | Maxime |
| **Acteur(s)** | Élèves |
| **Priorité** | Indispensable |

### Description

Cette fonctionnalité permet à l'élève d'assembler, organiser et modifier sa suite d'instructions nécessaire aux déplacements du robot sur la grille (son programme). L'interface permet à l'élève de construire son programme via des blocs d'instructions (RM-04) : il pourra les ajouter, les supprimer, les déplacer et configurer les répétitions au besoin, et ce dans la limite des règles imposées par le niveau.

### Exigences fonctionnelles

| ID | Exigence |
|---|---|
| **EF-02.1** | Le jeu doit permettre à l'élève d'ajouter un bloc d'instruction à son programme (RM-04). |
| **EF-02.2** | Le jeu doit permettre à l'élève de déplacer un bloc d'instruction dans son programme. |
| **EF-02.3** | Le jeu doit permettre à l'élève de supprimer un bloc d'instruction de son programme. |
| **EF-02.4** | Le jeu doit conserver l'ordre séquentiel des blocs d'instructions défini par l'élève (RM-03). |
| **EF-02.5** | Le jeu doit permettre à l'élève de définir le nombre de répétitions si c'est un bloc d'instruction de type « Répéter » (RM-04) et de pouvoir insérer des instructions dans ce bloc. |

### Critères d'acceptation

- **CA-02.1 :** Dans un niveau autorisant les instructions Avancer, Tourner à gauche et Tourner à droite (RM-04), lorsque l'élève ajoute les blocs Avancer, Tourner à droite et Avancer, les trois blocs d'instructions apparaissent dans cet ordre dans son programme (RM-03).
- **CA-02.2 :** Dans un niveau où il y a trois blocs d'instructions, lorsque l'élève supprime le deuxième bloc, celui-ci disparaît du programme et les deux autres blocs conservent leur position.
- **CA-02.3 :** Si un niveau autorise le bloc « Répéter » (RM-04), lorsque l'élève configure une répétition de 3 et que ce bloc contient deux instructions « Avancer », le programme répète 3 fois la séquence des 2 instructions « Avancer ».
- **CA-02.4 :** Si un élève clique sur une instruction non disponible pour le niveau, l'instruction cliquée est bloquée et l'élève ne peut donc pas l'utiliser.

---

## F-03 — Exécution du programme

| | |
|---|---|
| **Auteur** | Mehdi |
| **Acteur(s)** | Élèves |
| **Priorité** | Indispensable |

### Description

Cette fonctionnalité permet à l'élève de lancer son programme afin d'observer les déplacements du robot sur la grille. Le jeu permet deux modes de lecture du programme : continue ou pas à pas (RM-03). Le bloc qui est joué est visuellement mis en avant et synchronisé avec les mouvements du robot, ce qui permet à l'élève d'ajuster son programme, si nécessaire, en fonction du résultat.

### Exigences fonctionnelles

| ID | Exigence |
|---|---|
| **EF-03.1** | Le jeu doit permettre à l'élève de lancer l'exécution complète de son programme via un bouton « Exécution complète » (RM-03). |
| **EF-03.2** | Le jeu doit permettre à l'élève d'exécuter son programme instruction par instruction via le bouton « Pas suivant » (RM-03). |
| **EF-03.3** | Le jeu doit déplacer le robot d'une case vers l'avant lors de l'exécution d'une instruction « Avancer » (RM-03, RM-04). |
| **EF-03.4** | Le jeu doit modifier l'orientation du robot vers la gauche lors de l'exécution d'une instruction « Tourner à gauche » (RM-03, RM-04). |
| **EF-03.5** | Le jeu doit modifier l'orientation du robot vers la droite lors de l'exécution d'une instruction « Tourner à droite » (RM-03, RM-04). |
| **EF-03.6** | Le jeu doit montrer visuellement le bloc en cours d'exécution. |
| **EF-03.7** | Le jeu doit permettre à l'élève de pouvoir modifier un bloc d'instruction à une étape précisée. |

### Critères d'acceptation

- **CA-03.1 :** Si le robot est orienté vers le haut et que le programme contient une instruction « Avancer » (RM-04), lorsque l'élève lance l'exécution via le bouton « Pas suivant » (RM-03), le robot se déplace d'une case vers le haut.
- **CA-03.2 :** Pour un robot orienté vers le haut, lorsque l'élève exécute l'instruction « Tourner à droite » (RM-04), le robot reste sur la même case et s'oriente vers la droite.
- **CA-03.3 :** Pour un programme contenant trois instructions, lorsque l'élève utilise le bouton « Pas suivant » (RM-03) trois fois, une seule instruction est exécutée à chaque pression et les trois instructions sont complétées après la troisième pression.
- **CA-03.4 :** Si un programme ne contient aucune instruction (programme vide), lorsque l'élève tente de lancer son exécution (RM-03), aucun déplacement du robot n'est effectué.

---

## F-04 — Gestion des essais et des retours au joueur

| | |
|---|---|
| **Auteur** | Robin |
| **Acteur(s)** | Élèves |
| **Priorité** | Indispensable |

### Description

Cette fonctionnalité garantit un accompagnement pédagogique bienveillant lors des erreurs de l'élève. Si une collision est détectée ou que le robot sort de la grille (RM-01), le jeu interrompt l'exécution du programme sans sanction culpabilisante et fournit un message expliquant l'erreur, afin que l'élève se corrige lui-même.

### Exigences fonctionnelles

| ID | Exigence |
|---|---|
| **EF-04.1** | Le jeu doit détecter lorsqu'une instruction provoque une collision entre le robot et un mur (D-01.4). |
| **EF-04.2** | Le jeu doit détecter lorsqu'une instruction entraîne le robot en dehors des limites de la grille (RM-01). |
| **EF-04.3** | Le jeu doit afficher un message indiquant la cause de l'échec de l'essai. |
| **EF-04.4** | Le jeu doit indiquer l'étape à laquelle l'exécution a été interrompue lorsqu'une collision ou une sortie de grille se produit. |
| **EF-04.5** | Le jeu doit permettre à l'élève de modifier son programme après un essai non réussi. |
| **EF-04.6** | Le jeu doit permettre à l'élève de relancer l'exécution après avoir modifié son programme (RM-03). |

### Critères d'acceptation

- **CA-04.1 :** Si le robot est situé devant un mur (D-01.4) et que l'élève exécute une instruction « Avancer » (RM-04) entraînant une collision, l'exécution s'arrête et un message indique par exemple : « Le robot s'est cogné dans un mur à l'étape 4 », permettant à l'élève de modifier ses blocs d'instructions et de corriger l'essai.
- **CA-04.2 :** Lorsqu'un robot situé sur le bord de la grille (RM-01) et orienté vers l'extérieur exécute une instruction « Avancer » (RM-04), l'exécution s'arrête et un message indique que le robot a tenté de sortir de la grille, en précisant qu'il faut modifier l'instruction à l'étape 5, par exemple.
- **CA-04.3 :** Lorsqu'un programme provoque une collision, si l'élève supprime le bloc responsable et relance son programme (RM-03), le jeu exécute le programme modifié.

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