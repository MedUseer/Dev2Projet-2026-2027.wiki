# Cahier des charges - Jeux de programmation pour enfant entre 8 et 12 ans

> **Note sur l'utilisation de l'IA :** L'IA a été utilisé uniquement pour la formulation et la correction des phrases. ( modèle utilisé : Gemini 3 et Claude (Anthropic) Opus 5.5 )

##  Informations générales

**Auteurs du document :** Groupe 2TL2-1 -> Mehdi(MedUseer),Hongkun(Dambo6),Robin(RobinCh),Maxime(maximebauduin2301-tech)

**Historique :**

| Version | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ |
| v0.1 | 17/10/2026 | Version initiale, après l’entretien avec le responsable | Aucun |
| v0.2 | 29/10/2026 | Ajustement de la mise en forme, corrections et ajouts de précisions | Relecture par Gemini 3.1 Pro |
| v0.3 | 9/11/2026 | Ajustement en fonction du feedback | Relecture par Gemini 3.1 Pro |
| v0.4 | 5/12/2026 | Modification du cahier suivant le feedback et le développement du projet | Relecture par Claude (Anthropic) Opus 5.5 |
| v0.5 | 5/12/2026 | Modification du cahier en ajoutant ce qu'il faut pour le bloc conditionnel | Relecture par Claude (Anthropic) Opus 5.5 |
| v1.0 | 15/12/2026 | Adaptation du cahier en fonction du projet fini | Aucun | 


**Date de validation par le client :** En attente de la validation de la version 1.0 par le responsable du club

### Table des matières
1. [Contexte](#1-contexte)
2. [Description générale](#2-description-générale) (dont [règles métier](#24-règles-métier) et [données](#25-données-))
3. Exigences [fonctionnelles](#31-exigences-fonctionnelles) et [non fonctionnelles](#32-exigences-non-fonctionnelles)
4. [Contraintes](#4-contrainte)
5. [Livrables et planning](#5-planification-et-livrables)
6. Validation du projet




###  Conventions d’identification

| Élément| Format| Exemple|
| ------ | ------ | ------ |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx  | D-02 |
| Fonctionnalité  | F-xx  | F-03 |
| Exigence fonctionnelle  | EF-xx.y(xx = numéro de la fonctionnalité associée) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |


##  1. Contexte
### 1.1. Présentation du client / de l'entreprise
* **Client** : Hélène Vandamme, responsable du « Club des Petits Codeurs » situé à la bibliothèque des Tilleuls.
* **Contexte métier et enjeux** : Le club accueille chaque mercredi après-midi douze enfants âgés de 8 à 12 ans pour leur enseigner les bases de la programmation de manière ludo-pédagogique. Actuellement, les activités se font sans ordinateur (sur grille en papier avec un robot dessiné). Cette méthode traditionnelle est très formatrice mais chronophage, et le nombre d'essais par séance est limité.

### 1.2. Présentation du projet
* **Problématique** : L'apprentissage papier actuel limite les essais des enfants en raison du temps de préparation et de correction manuelle.
* **Grandes lignes du projet** : Développement d'un jeu pédagogique sur ordinateur reproduisant la mécanique de la grille et du robot, incluant un outil de création de niveaux intégré pour la formatrice.

### 1.3. Objectifs du projet
* **Résolution concrète** : Permettre aux enfants de multiples tentatives et de tester leurs programmes informatiques rapidement et de manière autonome.
* **Plus-value** : Offrir à la formatrice un outil de création et de validation de niveaux sur mesure pour s'adapter au rythme de chaque enfant.


## 2. Description Générale
### 2.1 vue d’ensemble du projet et de son environnement
* L'application est sur les ordinateurs de la bibliothèque qui sont sous système linux.
* La connexion n’est pas fiable.
* La sauvegarde de la progression est associée à un nom dans une liste d’élèves.
* 6 ordinateurs pour 12 enfants donc 2 par PC.

### 2.2 Profils utilisateurs
|Acteur|Description|
|---|---|
|Formatrice|Animatrice du club qui crée les niveaux. <br> Niveau informatique : bureautique, notions de programmation.|
|Joueur| Enfant accueilli au club, jouant au jeu. <br> Niveau informatique : débutant. <br> lecture difficile pour certains d’entre eux.|

### 2.3 Périmètre
**Inclus :** 

* Un robot
* Une grille
* Des instructions de base

**Exclus :**  

* Des comptes en ligne
* Un système d'indices
* Un classement
* Des mécaniques de type "Game Over" punitives

### 2.4 Règles Métier
* **RM-01** : La dimensions de la grille de taille 5x5 minimum et 10x10 maximum. <br>
* **RM-02** : cotation du niveau en fonction du nombre d’instructions : 
    * aussi court que la formatrice : 3 étoiles
    * jusqu’à 2 instructions de plus : 2 étoiles
    * au delà : 1 étoile <br>
* **RM-03** : Le robot exécute de manière séquentielle les instructions fournies. <br>
* **RM-04** : Les instructions disponibles sont limitées (avancer, tourner à gauche et à droite, ramasser une gemme, répéter un groupe d’instruction un nombre fixe de fois, exécuter un groupe d'instructions selon qu'une gemme ou un mur se trouve devant le robot « Si … devant / Sinon » ) <br>
* **RM-05** : Chaque case de la grille est exclusive : elle ne peut contenir qu'un seul élément à la fois parmi le vide (sol), un mur, une gemme, la case de départ ou la case d'arrivée. <br>
* **RM-06** : Les murs constituent des obstacles infranchissables, toute tentative du robot de traverser un mur entraîne un échec de l'essai. <br>
* **RM-07** : Les gemmes sont des objets optionnels placés sur la grille que le robot doit collecter via l'instruction dédiée. <br>
* **RM-08** : La case d'arrivée matérialise l'objectif final que le robot doit atteindre pour valider et terminer le niveau. <br>

### 2.5 Données :
* **D-01 Niveaux** : Un niveau est défini par ses dimensions (grille), la position de départ du robot, la position d'arrivée, ainsi que les positions des murs, des gemmes et la liste des instructions autorisées.
    * _Contenu détaillé_ :
        * D-01.1 : Dimensions de la grille.
        * D-01.2 : Position de départ.
        * D-01.3 : Position d’arrivée.
        * D-01.4 : Positions des murs.
        * D-01.5 : Positions des gemmes.
        * D-01.6 : Liste des instructions autorisées pour le niveau.
        * D-01.7 : Le nombre maximal d'instructions autorisé du niveau.


    * _Volume_ : Variable, défini et enrichi au fil du temps par la formatrice selon la progression des enfants.  
    * _Conservation_ : Stockage permanent par défaut dans l'application, avec possibilité de modification ou de suppression à tout moment par la formatrice.
    * _Opérations_ : Création, modification, consultation et suppression d'un niveau par la formatrice.

* **D-02 Joueur** : Un joueur est défini par son pseudonyme et sa progression dans les niveaux.
    * _Contenu_ : Pseudonyme/identifiant du joueur, avancement dans les niveaux(niveaux réussis, étoiles obtenues).
    * _Volume_ :  maximum 12 joueurs par séance (répartis sur 6 ordinateurs).
    * _Conservation_ : Sauvegarde locale conservée pendant toute la durée des ateliers du club.
    * _Opérations_ : Saisie/sélection du profil au démarrage, mise à jour de la progression après la réussite d'un niveau, suppression ou réinitialisation par la formatrice.

* **D-03 Programmes** :
* _Contenu_ : Suite ordonnée de blocs d'instructions assemblés par l'élève (incluant les blocs simples et les blocs de répétition avec leur nombre de tours et les blocs conditionnels avec leur condition).
* _Volume_ : Un programme actif par joueur et par niveau en cours.
* _Origine_ : Généré par les actions de l'élève dans l'interface de construction.

* **D-04 Tentatives / Essais**:
* _Contenu_ : Historique des exécutions (nombre d'essais effectués, état de réussite ou d'échec, étape de l'erreur en cas de collision ou de sortie de grille, nombre d'instructions utilisées pour le calcul des étoiles).
* _Volume_ : Plusieurs tentatives par niveau et par joueur.
* _Origine_ : Enregistré dynamiquement par le système lors des lancements d'exécution ("Exécution complète" ou "Pas suivant").

|Acteur|Fonctionnalités|
|---|---|
|Joueur|EF-01, EF-02, EF-03, EF-04|

## 3. Exigences

### 3.1 Exigences fonctionnelles

**Vue d'ensemble et MVP**

| ID | Fonctionnalité | Acteur(s) | Priorité |
| ------ | ------ | ------ | ------ |
| F-01 | Affichage du niveau (grille, robot, obstacles, gemmes) | Joueur | Indispensable (MVP) |
| F-02 | Construction du programme (assemblage de blocs d'instructions) | Joueur | Indispensable (MVP) |
| F-03 | Exécution du programme (continu ou pas-à-pas) | Joueur | Indispensable (MVP) |
| F-04 | Gestion des essais, des erreurs et des retours neutres | Joueur | Indispensable (MVP) |

### Objectif du MVP

La première version du jeu permet à la cliente d'**afficher un niveau sur le plateau de jeu, de l'imprimer et de le distribuer à ses élèves**. Les enfants peuvent ainsi découvrir un niveau sur papier avant que le jeu complet ne soit disponible. Le reste du jeu sera ajouté petit à petit, en s'appuyant sur cette base.

### Ce que le MVP livre

Le MVP affiche un plateau de jeu (en console) qui contient :

| Élément | Description |
|---|---|
| Le titre | Le nom du niveau |
| Les instructions disponibles | Les instructions que l'enfant pourra utiliser dans ce niveau |
| Les murs | Les cases que le robot ne peut pas traverser |
| Le robot | Sa position et sa direction sur le plateau |
| La case de départ | L'endroit d'où le robot part |
| La case d'arrivée | L'endroit que le robot doit atteindre |

Le MVP contient un seul niveau, créé par l'équipe. Il n'y a pas d'outil de création de niveaux.

### Objectif de la V1.0

La version v1.0 permet à la cliente de créer et valider un niveau, elle pourra ensuite partager son niveau à ses élèves. Les élèves pourront résoudre le niveaux, adapter son programme, voir ses résultats.

| ID | Fonctionnalité | Acteur(s) | Priorité |
| ------ | ------ | ------ | ------ |
| F-01 | Affichage du niveau (grille, robot, obstacles, gemmes) | Joueur | Indispensable |
| F-02 | Construction du programme (assemblage de blocs d'instructions) | Joueur | Indispensable |
| F-03 | Exécution du programme (continu ou pas-à-pas) | Joueur | Indispensable |
| F-04 | Gestion des essais, des erreurs et des retours neutres | Joueur | Indispensable |
| F-05 | Outil de création et de paramétrage des niveaux (grille, murs, gemmes, arrivée) | Formatrice | Indispensable |
| F-06 | Validation et test de la solution de référence d'un niveau | Formatrice | indispensable |

### Ce que la version 1.0 livre

La version 1.0 livre l'ensemble des fonctionnalité.

| Élément | Description |
|---|---|
| F-01 | affichage du niveau |
| F-02 | Construction du programme |
| F-03 | Excécution du programme |
| F-04 | Gestion essais/erreurs et attribtuion des étoiles |
| F-05 | Création du niveau |
| F-06 | Validation du niveau |



### F-01 — Affichage du niveau

| | |
|---|---|
| **Auteur** | Mehdi |
| **Acteur(s)** | Joueur |
| **Priorité** | Indispensable |

**Description**

Cette fonctionnalité permet à l'élève, lorsqu'il démarre le niveau, de visualiser l'ensemble des éléments graphiques et interactifs de ce niveau. Cela comprend la grille aux dimensions configurées (RM-01), la position de départ du robot, la case d'arrivée, les murs, les gemmes ainsi que les instructions autorisées pour l'élève (RM-04).

**Exigences**

| ID | Exigence |
|---|---|
| **EF-01.1** | Le jeu doit être affiché sur une grille respectant les dimensions du niveau (RM-01, D-01.1). |
| **EF-01.2** | Le jeu doit afficher la case de départ (le robot) à la position de départ (D-01.2). |
| **EF-01.3** | Le jeu doit afficher toutes les gemmes (D-01.5) et tous les murs (D-01.4) du niveau. |
| **EF-01.4** | Le jeu doit afficher le titre du niveau. |
| **EF-01.5** | Le jeu doit afficher uniquement les blocs d'instructions autorisées pour le niveau (RM-04, D-01.6). |
| **EF-01.6** | Le jeu indique via un compteur le nombre d'instructions utilisées par l'élève. |

**Critères d'acceptation**

- **CA-01.1 :** Lorsque l'élève ouvre un jeu avec un niveau n'autorisant que certaines instructions (RM-04), par exemple : avancer, tourner à gauche et tourner à droite, alors seuls ces blocs d'instructions peuvent être utilisés et sont proposés parmi les instructions disponibles.
- **CA-01.2 :** Lorsqu'un élève réalise un programme contenant trois instructions et que le programme a une limite de, par exemple, 10 instructions maximum, alors un compteur affiche « 3 / 10 instructions ».
- **CA-01.3 :** Si la grille d'un niveau comporte 7 colonnes et 7 lignes (RM-01), lorsque l'élève ouvre le niveau, alors le jeu affiche une grille de 49 cases.
- **CA-01.4 :** Un niveau comportant un robot (D-01.2), une case d'arrivée (D-01.3), des gemmes (D-01.5), plusieurs murs (D-01.4) ainsi que le bouton « Pas suivant » et le bouton d'exécution complète (RM-03) fait apparaître tous ces éléments aux positions définies pour ce niveau.
- **CA-01.5 :** Lorsque l'élève ouvre un niveau, le titre du niveau est visible à l'écran.

**Données impliquées** : D-01 (données de niveaux)

---

### F-02 — Construction du programme

| | |
|---|---|
| **Auteur** | Robin |
| **Acteur(s)** | Joueur |
| **Priorité** | Indispensable |

**Description**

Cette fonctionnalité permet à l'élève d'assembler, organiser et modifier leur suite d'instructions nécessaire aux déplacements du robot sur la grille (son programme). L'interface permet de construire le programme via des blocs d'instructions (RM-04) : il peut les ajouter, les supprimer, les déplacer, configurer les répétitions au besoin et configurer la bloc conditionnel, et ce dans la limite des règles imposées par le niveau.

**Exigences**

| ID | Exigence |
|---|---|
| **EF-02.1** | Le jeu doit permettre à l'élève d'ajouter un bloc d'instruction à son programme (RM-04). |
| **EF-02.2** | Le jeu doit permettre à l'élève de déplacer un bloc d'instruction dans son programme. |
| **EF-02.3** | Le jeu doit permettre à l'élève de supprimer un bloc d'instruction de son programme. |
| **EF-02.4** | Le jeu doit conserver l'ordre séquentiel des blocs d'instructions défini par l'élève (RM-03). |
| **EF-02.5** | Le jeu doit permettre à l'élève de définir le nombre de répétitions si c'est un bloc d'instruction de type « Répéter » (RM-04) et de pouvoir insérer des instructions dans ce bloc. |
| **EF-02.6** | Le jeu doit permettre à l'élève d'ajouter un bloc « Si … devant / Sinon », de choisir sa condition (gemme ou mur) et d'insérer des instructions dans ses parties « Si » et « Sinon » (RM-04). |

**Critères d'acceptation**

- **CA-02.1 :** Dans un niveau autorisant les instructions Avancer, Tourner à gauche et Tourner à droite (RM-04), lorsque l'élève ajoute les blocs Avancer, Tourner à droite et Avancer, les trois blocs d'instructions apparaissent dans cet ordre dans son programme (RM-03).
- **CA-02.2 :** Dans un niveau où il y a trois blocs d'instructions, lorsque l'élève supprime le deuxième bloc, celui-ci disparaît du programme et les deux autres blocs conservent leur position.
- **CA-02.3 :** Si un niveau autorise le bloc « Répéter » (RM-04), lorsque l'élève configure une répétition de 3 et que ce bloc contient deux instructions « Avancer », le programme répète 3 fois la séquence des 2 instructions « Avancer ».
- **CA-02.4 :** Une instruction non disponible pour le niveaux, n'apparaitra pas dans les instructions autorisées pour ce niveau.
- **CA-02.5 :** Le joueur pourra imbriquée les instructions répéter et de condition.

**Données impliquées** : D-01.6 (liste des instructions autorisées)

---

### F-03 — Exécution du programme

| | |
|---|---|
| **Auteur** | Hongkun |
| **Acteur(s)** | Joueur |
| **Priorité** | Indispensable |

**Description**

Cette fonctionnalité permet à l'élève de lancer leur programme afin d'observer les déplacements du robot sur la grille. Le jeu permet deux modes de lecture du programme : continue ou pas à pas (RM-03). Le bloc qui est joué est visuellement mis en avant et synchronisé avec les mouvements du robot, ce qui permet à l'élève d'ajuster son programme, si nécessaire, en fonction du résultat.

**Exigences**

| ID | Exigence |
|---|---|
| **EF-03.1** | Le jeu doit permettre à l'élève de lancer l'exécution complète de son programme via un bouton « Exécution complète » (RM-03). |
| **EF-03.2** | Le jeu doit permettre à l'élève d'exécuter son programme instruction par instruction via le bouton « Pas suivant » (RM-03). |
| **EF-03.3** | Le jeu doit déplacer le robot d'une case vers l'avant lors de l'exécution d'une instruction « Avancer » (RM-03, RM-04). |
| **EF-03.4** | Le jeu doit modifier l'orientation du robot vers la gauche lors de l'exécution d'une instruction « Tourner à gauche » (RM-03, RM-04). |
| **EF-03.5** | Le jeu doit modifier l'orientation du robot vers la droite lors de l'exécution d'une instruction « Tourner à droite » (RM-03, RM-04). |
| **EF-03.6** | Le jeu doit montrer visuellement le bloc en cours d'exécution. |
| **EF-03.7** | Le jeu doit exécuter les instructions de la partie « Si » lorsque la condition est vraie devant le robot (gemme ou mur), et celles de la partie « Sinon » dans le cas contraire (RM-03, RM-04). |

**Critères d'acceptation**

- **CA-03.1 :** Si le robot est orienté vers le haut et que le programme contient une instruction « Avancer » (RM-04), lorsque l'élève lance l'exécution via le bouton « Pas suivant » (RM-03), le robot se déplace d'une case vers le haut.
- **CA-03.2 :** Pour un robot orienté vers le haut, lorsque l'élève exécute l'instruction « Tourner à droite » (RM-04), le robot reste sur la même case et s'oriente vers la droite.
- **CA-03.3 :** Pour un programme contenant trois instructions, lorsque l'élève utilise le bouton « Pas suivant » (RM-03) trois fois, une seule instruction est exécutée à chaque pression et les trois instructions sont complétées après la troisième pression.
- **CA-03.4 :** Si un programme ne contient aucune instruction (programme vide), lorsque l'élève tente de lancer son exécution (RM-03), aucun déplacement du robot n'est effectué.
- **CA-03.5 :** Si un mur se trouve devant le robot et que le programme contient « Si mur devant : Tourner à droite / Sinon : Avancer », le robot tourne à droite sans avancer.

**Données impliquées** : D-01.1, D-01.2 (dimensions et position de départ du robot)

---

### F-04 — Gestion des essais et attribution des étoiles

| | |
|---|---|
| **Auteur** | Maxime |
| **Acteur(s)** | Joueur |
| **Priorité** | Indispensable |

**Description**

Cette fonctionnalité garantit un accompagnement pédagogique bienveillant lors des erreurs de l'élève. Si une collision est détectée ou que le robot sort de la grille (RM-01), le jeu interrompt l'exécution du programme sans sanction culpabilisante et fournit un message expliquant l'erreur, afin que l'élève se corrige lui-même. Un suivi de réussite, en système d'étoiles. L'élève se verra attribuer des étoiles allant de 1 à 3 suivant le nombre d'instructions qu'il a.

**Exigences**

| ID | Exigence |
|---|---|
| **EF-04.1** | Le jeu doit détecter lorsqu'une instruction provoque une collision entre le robot et un mur (D-01.4). |
| **EF-04.2** | Le jeu doit détecter lorsqu'une instruction entraîne le robot en dehors des limites de la grille (RM-01). |
| **EF-04.3** | Le jeu doit afficher un message indiquant la cause de l'échec de l'essai. |
| **EF-04.4** | Le jeu doit indiquer l'étape à laquelle l'exécution a été interrompue lorsqu'une collision ou une sortie de grille se produit. |
| **EF-04.5** | Le jeu doit permettre à l'élève de modifier son programme après un essai non réussi. |
| **EF-04.6** | Le jeu doit permettre à l'élève de relancer l'exécution après avoir modifié son programme (RM-03). |
| **EF-04.7** | Attribution des étoiles suivant (RM-02). |

**Critères d'acceptation**

- **CA-04.1 :** Si le robot est situé devant un mur (D-01.4) et que l'élève exécute une instruction « Avancer » (RM-04) entraînant une collision, l'exécution s'arrête et un message indique par exemple : « Le robot s'est cogné dans un mur à l'étape 4 », permettant à l'élève de modifier ses blocs d'instructions et de corriger l'essai.
- **CA-04.2 :** Lorsqu'un robot situé sur le bord de la grille (RM-01) et orienté vers l'extérieur exécute une instruction « Avancer » (RM-04), l'exécution s'arrête et un message indique que le robot a tenté de sortir de la grille, en précisant qu'il faut modifier l'instruction à l'étape 5, par exemple.
- **CA-04.3 :** Lorsqu'un programme provoque une collision, si l'élève supprime le bloc responsable et relance son programme (RM-03), le jeu exécute le programme modifié.

**Données impliquées** : D-01.1, D-01.4, D-01.6 (dimensions de la grille, positions des murs et la liste des instructions autorisées)

---
---

### F-05 — Outil de création et de paramétrage des niveaux

| | |
|---|---|
| **Auteur** | Mehdi |
| **Acteur(s)** | Formatrice |
| **Priorité** | Indispensable |

**Description**

Cette fonctionnalité permet à la formatrice de créer un nouveau niveau adapté au rythme de ses élèves. Le jeu lui pose les questions une par une dans la console : le titre, les dimensions de la grille (RM-01), la position de départ du robot, la case d'arrivée (RM-08), les instructions autorisées (RM-04), le nombre maximal d'instructions, puis les gemmes (RM-07) et les murs (RM-06). Chaque réponse est vérifiée : si elle est invalide, un message explique le problème et la question est reposée. Après chaque réponse valide, la grille affichée dans la fenêtre du jeu est mise à jour, ce qui permet à la formatrice de voir son niveau se construire au fur et à mesure.

**Exigences**

| ID | Exigence |
|---|---|
| **EF-05.1** | Le jeu doit permettre à la formatrice de donner un titre au niveau et doit l'afficher dans l'en-tête de la fenêtre (D-01.8). |
| **EF-05.2** | Le jeu doit permettre à la formatrice de choisir les dimensions de la grille au format « lignes x colonnes » (ex. 5x5) et doit refuser les dimensions en dehors de 5 à 10 (RM-01, D-01.1). |
| **EF-05.3** | Le jeu doit permettre à la formatrice de placer la case de départ du robot ; le robot y est placé orienté vers le haut (D-01.2). |
| **EF-05.4** | Le jeu doit permettre à la formatrice de placer la case d'arrivée (RM-08, D-01.3). |
| **EF-05.5** | Le jeu doit permettre à la formatrice de choisir les instructions autorisées parmi : avancer (a), tourner à droite (d), tourner à gauche (g), répéter (r), condition « Si … devant / Sinon » (s) et ramasser une gemme (c) (RM-04, D-01.6). |
| **EF-05.6** | Le jeu doit permettre à la formatrice de définir le nombre maximal d'instructions du niveau, qui doit être un entier supérieur à 0 (D-01.7). |
| **EF-05.7** | Le jeu doit permettre à la formatrice de choisir un nombre de gemmes puis de placer chacune d'elles sur la grille (RM-07, D-01.5). |
| **EF-05.8** | Le jeu doit permettre à la formatrice de choisir un nombre de murs puis de placer chacun d'eux sur la grille (RM-06, D-01.4). |
| **EF-05.9** | Le jeu doit refuser une position en dehors de la grille, négative ou sur une case déjà occupée (RM-05). |
| **EF-05.10** | Le jeu doit refuser un nombre de gemmes ou de murs supérieur au nombre de cases encore libres (RM-05). |
| **EF-05.11** | En cas de saisie invalide, le jeu doit afficher un message expliquant l'erreur (ENF-09). |
| **EF-05.12** | Le jeu doit mettre à jour l'affichage de la grille après chaque élément placé. |

**Critères d'acceptation**

- **CA-05.1 :** Lorsque la formatrice saisit les dimensions « 7x7 » (RM-01), alors une grille de 7 lignes et 7 colonnes (49 cases) s'affiche dans la fenêtre du jeu.
- **CA-05.2 :** Lorsque la formatrice saisit les dimensions « 4x12 », alors le jeu affiche un message indiquant que les dimensions doivent être comprises entre 5 et 10, et redemande les dimensions.
- **CA-05.3 :** Sur une grille 5x5, lorsque la formatrice place le robot en « 2,2 », alors le robot apparaît sur la case de la ligne 2 et de la colonne 2, orienté vers le haut.
- **CA-05.4 :** Si le robot est en « 2,2 » et que la formatrice place la case d'arrivée en « 2,2 » (RM-05), alors le jeu affiche « Attention la case est déjà occupée, veuillez choisir un autre emplacement. » et redemande la position.
- **CA-05.5 :** Sur une grille 5x5, lorsque la formatrice place un mur en « 7,1 », alors le jeu indique que le numéro de ligne est en dehors de la grille et propose la valeur maximale possible (4).
- **CA-05.6 :** Lorsque la formatrice saisit les instructions « adg », alors seuls les blocs Avancer, Tourner à droite et Tourner à gauche apparaissent dans la zone des instructions autorisées (RM-04). Si elle saisit une lettre inconnue (ex. « x »), alors le jeu lui demande une instruction valide (a, d, g, r, c, s).
- **CA-05.7 :** Lorsque la formatrice saisit « 0 » ou « -3 » comme nombre maximal d'instructions, alors le jeu demande un entier supérieur à 0. Lorsqu'elle saisit « 10 », alors l'en-tête affiche « instructions en cours 0/10 ».
- **CA-05.8 :** Si la grille ne contient plus que 20 cases libres et que la formatrice demande 25 murs, alors le jeu affiche qu'il n'y a que 20 cases disponibles.

**Données impliquées** : D-01 (D-01.1 à D-01.8 : titre, dimensions, départ, arrivée, murs, gemmes, instructions autorisées, nombre maximal d'instructions)

---

### F-06 — Validation et test de la solution de référence d'un niveau

| | |
|---|---|
| **Auteur** | Mehdi - Robin - Hongkun - Maxime |
| **Acteur(s)** | Formatrice |
| **Priorité** | Indispensable |

**Description**

Cette fonctionnalité permet à la formatrice de vérifier qu'un niveau qu'elle vient de créer (F-05) est faisable avant de le partager à ses élèves. Une fois le niveau paramétré, elle construit un programme avec les blocs d'instructions (F-02) et l'exécute en continu ou pas à pas (F-03), exactement comme un élève. Les mêmes messages d'erreur neutres sont affichés en cas de mur ou de sortie de grille (F-04). Lorsque le robot atteint l'arrivée, ce programme devient la solution de référence : son nombre d'instructions sert au calcul des étoiles (RM-02). Si la formatrice réussit plusieurs fois, le jeu garde la solution la plus courte. Le niveau ne peut être enregistré que s'il a été réussi au moins une fois ; il est alors ajouté à la liste des niveaux proposés aux élèves.

**Exigences**

| ID | Exigence |
|---|---|
| **EF-06.1** | Après le paramétrage du niveau, le jeu doit permettre à la formatrice de construire un programme et de l'exécuter avec les boutons « Exécution complète » et « Pas suivant » (RM-03). |
| **EF-06.2** | Le jeu doit refuser l'exécution d'un programme de test qui dépasse le nombre maximal d'instructions du niveau (D-01.7). |
| **EF-06.3** | Le jeu doit afficher le résultat du test : arrivée atteinte, collision avec un mur ou sortie de grille avec l'étape concernée, ou robot non arrivé (RM-06, RM-08). |
| **EF-06.4** | Le jeu doit remettre le niveau dans son état initial avant chaque nouveau test. |
| **EF-06.5** | Lorsque le test réussit, le jeu doit retenir le nombre d'instructions du programme comme solution de référence ; si un test plus court réussit ensuite, cette valeur est remplacée (RM-02, D-01.9). |
| **EF-06.6** | Le jeu doit permettre à la formatrice d'enregistrer le niveau via le bouton « enregistrer le niveau ». |
| **EF-06.7** | Le jeu doit refuser l'enregistrement si le paramétrage du niveau n'est pas terminé. |
| **EF-06.8** | Le jeu doit refuser l'enregistrement si le niveau n'a jamais été réussi en test. |
| **EF-06.9** | Le jeu doit refuser l'enregistrement si un niveau avec le même titre existe déjà. |
| **EF-06.10** | Le jeu doit enregistrer le niveau dans son état initial (et non dans l'état laissé par le dernier test) dans le fichier des niveaux (D-01), afin qu'il apparaisse dans la liste des niveaux du lanceur. |

**Critères d'acceptation**

- **CA-06.1 :** Si le niveau autorise 10 instructions maximum et que la formatrice lance un programme de 12 instructions, alors l'exécution ne démarre pas et le jeu affiche « Ton programme dépasse la limite de 10 instructions. »
- **CA-06.2 :** Si le programme de test fait avancer le robot dans un mur à la 3e instruction, alors l'exécution s'arrête et le jeu affiche que le robot s'est cogné dans un mur à l'étape 3 (RM-06).
- **CA-06.3 :** Après un test qui s'est terminé, lorsque la formatrice relance un programme, alors le robot repart de sa case de départ, et les gemmes et les murs sont à leur position initiale.
- **CA-06.4 :** Si la formatrice réussit le niveau avec 7 instructions puis avec 5 instructions, alors la solution de référence est de 5 instructions ; un élève qui réussit avec 5 instructions obtiendra 3 étoiles (RM-02).
- **CA-06.5 :** Si la formatrice clique sur « enregistrer le niveau » sans avoir réussi un test, alors le niveau n'est pas enregistré et le jeu affiche « Réussis ton niveau au moins une fois avant de l'enregistrer (ça définit les étoiles). »
- **CA-06.6 :** Si un niveau intitulé « Niveau 1 » existe déjà et que la formatrice enregistre un nouveau niveau avec le même titre, alors le jeu affiche « Un niveau avec ce titre existe déjà, impossible d'enregistrer. »
- **CA-06.7 :** Si le niveau a été réussi en test et que son titre est nouveau, lorsque la formatrice clique sur « enregistrer le niveau », alors le jeu affiche « enregistrement réussi !!! » et le niveau apparaît dans la liste du lanceur au prochain démarrage du jeu, avec le robot sur sa case de départ.

**Données impliquées** : D-01 (niveau complet, dont D-01.9 : nombre d'instructions de la solution de référence), D-03 (programme de test de la formatrice), D-04 (résultat des essais de test)


### 3.2 Exigences non fonctionnelles 

| Code | Exigences |
|:---:|---|
| **ENF-01** | L'interface de jeu doit être spécialement conçue pour un public d'enfants âgés de 8 à 12 ans, s'appuyant sur de grands éléments cliquables, des pictogrammes explicites (flèches de direction, couleurs distinctes) et une quantité de texte très limitée pour ne pas bloquer les enfants ayant un niveau de lecture fragile. |
| **ENF-02** | Le robot exécute de manière séquentielle les instructions fournies (RM-03), à la lettre et sans aucune correction automatique. L'enfant doit pouvoir observer l'exécution pas-à-pas ou continue pour identifier et comprendre ses erreurs par lui-même. |
| **ENF-03** | L'interface bannit tout ton culpabilisant, tout score négatif, tout classement inter-élèves et tout écran de défaite de type « Game over » ou « Perdu ». En cas d'obstacle ou d'oubli, le système affiche un message explicatif neutre (ex. « Le robot s'est cogné dans un mur à l'étape 4 »). |
| **ENF-04** | L'interface doit permettre d'assembler et de modifier un programme immédiatement (via des blocs d'instructions), sans nécessiter de formation préalable pour les élèves au niveau informatique débutant. |
| **ENF-05** | L'interface de jeu doit afficher un retour visuel aux interactions de l'utilisateur (clics, sélection de blocs) en moins de 100 millisecondes, et le chargement complet d'un niveau ne doit pas excéder 2 secondes. |
| **ENF-06** | L'application doit fonctionner de manière 100 % autonome et hors-ligne, sans aucune dépendance à une connexion Internet, afin de répondre aux contraintes d'instabilité du réseau de la bibliothèque. |
| **ENF-07** | S'agissant d'un public mineur, aucune donnée personnelle en dehors de l'identifiant joueur (D-02) ne doit être collectée, et aucun système de compte en ligne ne doit être utilisé. |
| **ENF-08** | L'application doit compatible avec le système d'exploitation Linux équipant le parc d'ordinateurs de la bibliothèque. |
| **ENF-09** | L'intégralité de l'interface et des messages de retour doit être rédigée en français. |


## 4. Contrainte

### Jeu d'instructions & Règles d'exécution

- Le jeu d'instructions disponible est strictement limité aux blocs autorisés pour le niveau joué (D-01.6), parmi : avancer, tourner à gauche, tourner à droite, ramasser une gemme et répéter un groupe d'instructions un nombre fixe de fois, exécuter un groupe d'instructions selon qu'une gemme ou un mur se trouve devant le robot « Si … devant / Sinon » (RM-04).

- Les répétitions s'effectuent sur un nombre de tours fixe (ex. 3 ou 5 fois) (RM-04), sans condition d'arrêt (type « tant que ») ni possibilité d'imbriquer une boucle dans une autre.

### Grille & Positionnement

- La grille de jeu respecte des dimensions paramétrées allant de 5×5 au minimum à 10×10 au maximum (RM-01 / D-01.1 / D-01).
- Les cases de la grille sont exclusives : une même case ne peut cumuler plusieurs objets parmi la position de départ (D-01.2 / D-02), la position d'arrivée (D-01.3 / D-05), les murs (D-01.4 / D-03) et les gemmes (D-01.5 / D-04).
- La case de départ (D-01.2), l'orientation initiale du robot et la case d'arrivée (D-01.3) sont fixes pour le niveau et non modifiables par le joueur pendant la résolution.

### Commandes de contrôle du robot

- L'interface doit obligatoirement proposer deux modes de lancement : le bouton **exécution complète** (exécution continue) et le bouton **Pas suivant** (exécution étape par étape).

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


## 5. Planification et livrables

## 5.1. Livrables

| ID | Livrable | Format | Modalité de remise |
|:---:|---|---|---|
| **L-01** | code source du jeu pour la formatrice | fichier python | Dépôt sur le repository GitHub du groupe. |
| **L-02** | Fichier avec l'interface du jeu pour les élèves| Un fichier .exe. | Fichier disponible sur le GitHub du groupe. |
| **L-03** | Le code source sur GitHub, avec un README qui explique comment lancer le jeu. | Repository GitHub privé contenant les fichiers sources du projet et un fichier `README.md` formaté. | URL du repository GitHub du groupe soumise pour la date limite. |

### 5.2. Échéances

| Date | Échéance |
|---|---|
| 18/10 | Remise du cahier des charges |
| 26/10 au 02/11 | Développement du MVP |
| 03/11 | Remise de la modélisation (Diagramme Use Case et fiches, Diagramme de classes, MVP, Diagramme de séquence) |
| 05/11 | Présentation du MVP + démo|
| 24/11 | Démo au client|
| 10/12 | Démo avancement du jeu|
| 04/01 | Présentation au client|

### 5.3. Organisation du travail

Chaque fonctionnalité à un responsable :

| Fonctionnalité | Responsable |
|---|---|
| F-01 Affichage du niveau | Mehdi |
| F-02 Composer son programme | Robin |
| F-03 Exécuter son programme | Hongkun|
| F-04 Gestion des essais | Maxime |
| F-05 Création d'un niveau | Mehdi |
| F-06 Validation et faisabilité du niveau créer | Mehdi - Robin - HongKun - Maxime |