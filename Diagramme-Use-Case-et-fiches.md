# Diagamme Use Case

<img width="532" height="492" alt="jeu_de_programmation_use_case drawio" src="https://github.com/user-attachments/assets/89abbf01-05c1-4430-b667-cf92cbc0924f" />

| Version | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ |
| v0.1 | 26/10/2026 | Version initiale | Aucun |

Fichier source : [jeu_de_programmation_use_case.drawio](https://github.com/user-attachments/files/34276155/jeu_de_programmation_use_case.drawio)

# Fiches Use Case
> **Remarque**: Ce fiche décrit le processus métier cible complet de ce projet de jeu pédagogique, certaines interactions avancées (telles que la configuration des blocs de boucles et les variables de direction) étant réservées aux versions ultérieures dans le code de base actuel (MVP) main.py.

* [F-01 - Affichage du niveau](#f-01--affichage-du-niveau)
* [F-02 - Construction du programme](#f-02--construction-du-programme)
* [F-03 - Exécution du programme](#f-03--exécution-du-programme)
* [F-04 - Gestion des essais et des retours au joueur](#f-04--gestion-des-essais-et-des-retours-au-joueur)
* F-05 - Création du niveau : non développés

## F-01 : Affichage du niveau

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v0.1 | Hongkun |26/10/2026 | Version initiale F-01 | Aide à la redaction: Reformulation des phrases par Gemini 3 |

### Résumé

Le joueur souhaite démarrer un niveau et visualiser les éléments graphiques et interactifs nécessaires à sa résolution.

### Acteurs

* **Acteur principal** : Joueur
* **Acteurs secondaires** : Aucun

### Précondition

* Le système a initialisé un niveau de jeu (ou un niveau par défaut est chargé).

### Postconditions

* **En cas de succès** : Le niveau est affiché avec la grille, le robot à sa position de départ, la case d’arrivée, les murs, les gemmes, le titre et les instructions autorisées. Le compteur d’instructions est initialisé.
* **En cas d’échec** : Le niveau ne peut pas être affiché correctement, le système informe le joueur de l’échec du chargement.

### Scénario nominal

1. Le joueur sélectionne et lance un niveau.
2. Le système affiche la grille aux dimensions configurées, comprises entre 5×5 et 10×10 (RM-01, D-01.1).
3. Le système affiche le robot à sa position de départ, la case d’arrivée, les murs et les gemmes (D-01.2 à D-01.5).
4. Le système affiche le titre du niveau et uniquement les blocs d’instructions autorisés (EF-01.4, EF-01.5, RM-04).
5. Le système affiche le compteur d’instructions utilisées et la limite applicable au programme (EF-01.6 et contraintes du niveau).

### Scénarios alternatifs

* **2.a.** : Si le niveau ne peut pas être chargé, le joueur est informé de l’erreur. Le comportement exact de l’erreur de chargement n’est pas détaillé dans les exigences.
* **5.a.** : Le niveau n’autorise qu’un sous-ensemble des instructions : seuls les blocs autorisés sont proposés.

### Traçabilité

* **Exigences couvertes** : EF-01.1 à EF-01.6.
* **Règles métier appliquées** : RM-01 et RM-04.
* **Données impliquées** : D-01.1 à D-01.6 (lecture).



## F-02 : Construction du programme

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v0.1 | Maxime |28/10/2026 | Version initiale F-02 | Aide à la redaction: Reformulation des phrases par Gemini 3 |

### Résumé

Le joueur assemble, organise et modifie une suite d’instructions destinée à déplacer le robot sur la grille.

### Acteurs

* **Acteur principal** : Joueur
* **Acteurs secondaires** : Aucun

### Précondition

* Le niveau est affiché à l’écran (F-01).

### Postconditions

* **En cas de succès** : Le programme du joueur est mis à jour avec les blocs autorisés, dans l’ordre choisi.
* **En cas d’échec** : Le programme reste inchangé si l’action demandée ne peut pas être effectuée.

### Scénario nominal

1. Le joueur sélectionne un bloc d’instruction parmi ceux autorisés pour le niveau.
2. Le joueur ajoute le bloc à son programme.
3. Le système conserve l’ordre séquentiel défini par le joueur (RM-03, EF-02.4).
4. Le joueur peut déplacer ou supprimer un bloc et configurer un bloc « Répéter » en indiquant un nombre fixe de répétitions et les instructions à répéter.
5. Le système actualise l’affichage du programme et le compteur d’instructions.

### Scénarios alternatifs

* **1.a. Instruction non autorisée** : le système bloque l’ajout d’un bloc qui n’est pas disponible pour le niveau (CA-02.4).
* **1.b. Le nombre maximal d’instructions du niveau est atteint** : le système doit empêcher le joueur de pouvoir ajouter autant d’instructions qu’il le souhaite.

### Traçabilité

* **Exigences couvertes** : EF-02.1 à EF-02.5.
* **Règles métier appliquées** : RM-03 et RM-04.
* **Données impliquées** : D-01.6 (lecture).



## F-03 : Exécution du programme

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v0.1 | Mehdi |26/10/2026 | Version initiale F-03 | Aide à la redaction: Reformulation des phrases par Gemini 3 |

### Résumé

Le joueur lance son programme pour observer les déplacements du robot sur la grille, soit en continu, soit instruction par instruction.

### Acteurs

* **Acteur principal** : Joueur
* **Acteurs secondaires** : Aucun

### Précondition

* Le niveau est affiché à l’écran (F-01).
* Le joueur a construit le programme à exécuter (F-02).

### Postconditions

* **En cas de succès** : Les instructions sont exécutées dans l’ordre et les mouvements du robot sont représentés visuellement, le bloc en cours d’exécution est mis en évidence.
* **En cas d’échec** : Si le programme est vide, aucun déplacement n’est effectué. En cas d’obstacle ou de sortie de grille, l’exécution est interrompue et le cas est traité dans F-04.

### Scénario nominal

1. Le joueur choisit l’exécution complète ou le mode « Pas suivant ».
2. Le système exécute les instructions dans l’ordre défini, sans correction automatique (RM-03, ENF-02).
3. Le système déplace ou oriente le robot selon l'instruction jouée (avancer, tourner à gauche, tourner à droite).
4. Le système met visuellement en évidence le bloc en cours d’exécution et synchronise sa mise en évidence avec les mouvements du robot.
5. En mode pas à pas, une seule instruction est exécutée à chaque pression sur « Pas suivant ».

### Scénarios alternatifs

* **2.a. Programme vide** : le système ne déplace pas le robot (CA-03.4).
* **2.b. Collision ou sortie de grille** : l’exécution s’arrête et le traitement du retour au joueur est décrit dans F-04.
* **4.a. Programme vide** : Si le programme ne contient aucune instruction, l'exécution est refusée et aucun déplacement du robot n'est effectué.

### Traçabilité

* **Exigences couvertes** : EF-03.1 à EF-03.7.
* **Règles métier appliquées** : RM-03 et RM-04.
* **Données impliquées** : programme du joueur et données de niveau nécessaires à l’exécution.



## F-04 : Gestion des essais et des retours au joueur

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v0.1 | Robin |29/10/2026 | Version initiale F-04 | Aide à la redaction: Reformulation des phrases par Gemini 3 |

### Résumé

Le système accompagne le joueur lorsqu’un essai échoue : il détecte une collision ou une sortie de grille, interrompt l’exécution et explique l’erreur de manière neutre et bienveillante.

### Acteurs

* **Acteur principal** : Joueur
* **Acteurs secondaires** : Aucun

### Précondition

* Un niveau est affiché et le joueur lance l’exécution d’un programme (F-03).

### Postconditions

* **En cas de succès** : Le joueur reçoit un message neutre indiquant la cause de l’échec et l’étape concernée ; il peut modifier son programme puis relancer l’exécution.
* **En cas d’échec** : Le programme se déroule normalement sans erreur.

### Scénario nominal

1. Le joueur lance l’exécution de son programme.
2. Le système exécute les instructions du programme.
3. Le système détecte une erreur éventuelle.
4. Le système interrompt l'exécution et affiche un message expliquant la cause de l'arrêt et l'étape concernée.
5. Le joueur peut modifier son programme et relancer un essai.

### Scénarios alternatifs

* **3.a. Collision avec un mur** : à l'étape 3, le système détecte une collision avec un mur. Il interrompt l'exécution et affiche le message correspondant.
* **3.b. Sortie de la grille** : à l'étape 3, le système détecte que le robot tente de sortir de la grille. Il interrompt l'exécution et affiche le message correspondant.

### Traçabilité

* **Exigences couvertes** : EF-04.1 à EF-04.6.
* **Règles métier appliquées** : RM-01 et RM-03.
* **Données impliquées** : positions des murs et limites de la grille (D-01.1 et D-01.4).