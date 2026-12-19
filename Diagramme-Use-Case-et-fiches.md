# Diagamme Use Case

<img width="602" height="552" alt="jeu_de_programmation_use_case drawio (1)" src="https://github.com/user-attachments/assets/1b154d53-7c44-40f5-8358-2d4a858e089a" />

| Version | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ |
| v0.1 | 26/10/2026 | Version initiale | Aucun |
| v1.0 | 18/12/2026 | Mise en conformité avec le CdC v1.0 | Aucun |

Fichier source : [jeu_de_programmation_use_case.drawio](https://github.com/user-attachments/files/36589122/jeu_de_programmation_use_case.1.drawio)


# Fiches Use Case

* [F-01 - Affichage du niveau](#f-01--affichage-du-niveau)
* [F-02 - Construction du programme](#f-02--construction-du-programme)
* F-03 - Exécution du programme
    * [F-03a : Exécuter le programme](#f-03a--exécuter-le-programme)
    * [F-03b : Exécuter une étape du programme](#f-03b--exécuter-une-étape-du-programme)
* F-04 - Gestion des essais/erreurs et attribution des étoiles
* F-05 - Création du niveau
* F-06 - Validation du niveau

## F-01 : Affichage du niveau

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v0.1 | Mehdi |26/10/2026 | Version initiale F-01 | Aide à la redaction: Reformulation des phrases par Gemini 3 |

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
| v0.2 | Maxime |05/12/2026| Modification suivant le feedback | Aide à la redaction: Reformulation des phrases par Claude (Antrhopic) Opus 5.5 |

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

1. Le système affiche les blocs d'instructions disponible pour le niveau (RM-04, EF-01.5).
2. Le joueur sélectionne et fait glisser un bloc d’instruction parmi ceux autorisés pour le niveau (RM-04, EF-01.5).
3. Le joueur ajoute le bloc ou il le souhaite à son programme. (EF-02.1).
4. Le système conserve l’ordre séquentiel défini par le joueur (RM-03, EF-02.4).
5. Le système actualise l’affichage du programme et le compteur d’instructions.
6. Le joueur lance l'exécution (F-03): le système lit les blocs de la zone "programme" dans l'ordre choisit par le joueur. 

### Scénarios alternatifs

* **2.a. Le nombre maximal d’instructions du niveau est atteint** : le système doit empêcher le joueur de pouvoir ajouter autant d’instructions qu’il le souhaite.
* **3.a. Bloc relâché en dehors d'une zone de dépôt : à l'étape 3, le joueur relâche le bloc ailleurs que sur la zone « programme » ou sur l'intérieur d'un bloc « Répéter ». Le système supprime la copie du bloc et n'ajoute rien : le programme reste inchangé. Retour à l'étape 2.
* **5.a. Supprimer un bloc : à l'étape 5, le joueur fait un clic droit sur un bloc du programme. Le système supprime ce bloc, avec tout son contenu s'il s'agit d'un bloc « Répéter » ou « Si ». Les autres blocs conservent leur ordre (EF-02.3, CA-02.2). Reprise à l'étape 5.
* **6.a. Programme vide : à l'étape 6, la zone « programme » ne contient aucun bloc. Program.set_instructions() renvoie False et aucune instruction n'est exécutée (CA-03.4). Retour à l'étape 2.
* **6.b. Bloc « Répéter » vide : à l'étape 6, un bloc « Répéter » ne contient aucune instruction. Il est transmis sous la forme [nombre_de_répétitions], puis refusé à l'exécution avec le message « Invalid block » (F-03, F-04). Retour à l'étape 2 pour compléter le bloc.

### Traçabilité

* **Exigences couvertes** : EF-02.1, EF-02.3, EF-02.4
* **Règles métier appliquées** : RM-03 et RM-04.
* **Données impliquées** : D-01.6 (lecture), D-03 Programmes (écriture).



## F-03 : Exécution du programme

## F-03a : Exécuter le programme
| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v0.1 | Hongkun |26/10/2026 | Version initiale F-03 | Aide à la redaction: Reformulation des phrases par Gemini 3 |
| v1.0 | Hongkun | 19/12/2026 | Prise en compte du feedback : distinction entre l'exécution complète (F-03a) et l'exécution pas-à-pas (F-03b), ajout des blocs « Répéter » / « Si … devant / Sinon » et alignement avec le CdC v1.0 | Aide à la rédaction : Reformulation des phrases par Gemini 4 Hydrogen |

### Résumé

Le joueur lance l'exécution complète de son programme afin d'enchaîner en une seule fois toutes les instructions dans l'ordre défini et d'observer immédiatement l'état final du robot et de la grille, jusqu'à la fin du programme, l'atteinte de la case d'arrivée ou une erreur.

### Acteurs

* **Acteur principal** : Joueur
* **Acteurs secondaires** : Aucun

### Précondition

* Le niveau est chargé et affiché à l'écran, avec une position de départ pour le robot et une case d'arrivée définie (F-01, D-01.2, D-01.3).
* L'espace de construction du programme est disponible (F-02) ; le programme peut être vide (cas traité dès l'étape 1.a).

### Postconditions

* **En cas de succès** : Toutes les instructions ont été exécutées dans l'ordre défini jusqu'à la fin du programme ou jusqu'à l'atteinte de la case d'arrivée (RM-08). La position et l'orientation du robot ainsi que l'état des gemmes ramassées sont mis à jour à l'écran, et l'état de la tentative est enregistré (D-04). Si la case d'arrivée est atteinte, l'extension F-04 attribue les étoiles (RM-02).
* **En cas d'échec** : Si le programme est vide ou si le robot est déjà sur la case d'arrivée, aucun déplacement n'est effectué. En cas de collision (RM-06), de sortie de grille (RM-01) ou de bloc invalide, l'exécution s'interrompt immédiatement, l'étape et la cause de l'échec sont enregistrées (D-04) et l'extension F-04 informe le joueur de manière neutre (ENF-03).

### Scénario nominal

1. Le joueur lance l'exécution complète de son programme (« Exécution complète », EF-03.1, RM-03).
2. Le système parcourt et exécute en une seule fois les instructions dans l'ordre défini par le joueur, sans animation ni correction automatique (RM-03, ENF-02).
3. Pour chaque instruction, le système applique l'action correspondante en interne (avancer, tourner à gauche ou à droite, ramasser une gemme, bloc « Répéter » ou bloc « Si … devant / Sinon » ; EF-03.3 à EF-03.5, EF-03.7, RM-04, RM-07).
4. Une fois toutes les instructions achevées (ou dès que la case d'arrivée est atteinte, RM-08), le système met à jour l'affichage du plateau avec l'état final et enregistre l'état de la tentative (D-04).

### Scénarios alternatifs

* **1.a. Programme vide** : à l'étape 1, le programme ne contient aucune instruction (CA-03.4). Le système n'effectue aucun déplacement et le cas d'utilisation s'arrête immédiatement.
* **1.b. Robot déjà sur la case d'arrivée** : à l'étape 1, le robot se trouve déjà sur la case d'arrivée (RM-08). Aucune nouvelle action n'est lancée ; le cas d'utilisation s'arrête immédiatement.
* **3.a. Bloc invalide (ex. bloc « Répéter » vide)** : à l'étape 3, un bloc mal formé est détecté (voir F-02, alternative 6.b). Le système interrompt immédiatement l'exécution, enregistre l'étape d'échec (D-04) et déclenche l'extension F-04.
* **3.b. Collision avec un mur** : à l'étape 3, une instruction « Avancer » dirige le robot vers un mur (RM-06, D-01.4). Le système interrompt immédiatement l'exécution, enregistre l'erreur et l'étape (D-04) et déclenche l'extension F-04.
* **3.c. Sortie des limites de la grille** : à l'étape 3, une instruction « Avancer » tente de faire sortir le robot de la grille (RM-01, D-01.1). Le système interrompt immédiatement l'exécution, enregistre l'erreur et l'étape (D-04) et déclenche l'extension F-04.
* **4.a. Case d'arrivée atteinte avant la fin du programme** : dès que le robot atteint la case d'arrivée (RM-08), les instructions restantes sont ignorées, l'affichage final est mis à jour et le système déclenche l'extension F-04 pour le calcul des étoiles (RM-02).

### Traçabilité

* **Exigences couvertes** : EF-03.1, EF-03.3 à EF-03.5 et EF-03.7 (critères d'acceptation CA-03.2, CA-03.4, CA-03.5).
* **Règles métier appliquées** : RM-01, RM-02 (via F-04), RM-03, RM-04, RM-06, RM-07 et RM-08.
* **Exigences non fonctionnelles liées** : ENF-02 et ENF-03.
* **Données impliquées** : D-01.1 à D-01.5 (lecture), D-03 Programmes (lecture), D-04 Tentatives / Essais (écriture).

## F-03b : Exécuter une étape du programme

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v1.0 | Hongkun | 19/12/2026 | Création suite au feedback demandant de distinguer l'exécution pas-à-pas (EF-03.2) de l'exécution complète (F-03a) | Aide à la rédaction : Reformulation des phrases par Gemini 4 Hydrogen |

### Résumé

Le joueur exécute son programme une seule action élémentaire à la fois (« Pas suivant ») afin d'observer précisément l'effet de chaque instruction et de repérer plus facilement ses erreurs.

### Acteurs

* **Acteur principal** : Joueur
* **Acteurs secondaires** : Aucun

### Précondition

* Le niveau est chargé et affiché à l'écran, avec une position de départ pour le robot et une case d'arrivée définie (F-01, D-01.2, D-01.3).
* L'espace de construction du programme est disponible (F-02) ; le programme peut être vide (cas traité dès l'étape 1.a).

### Postconditions

* **En cas de succès** : Une seule action élémentaire a été exécutée, le bloc concerné est mis en évidence (EF-03.6), la grille et l'avancement du programme sont mis à jour (D-04), et l'exécution reste en attente de la prochaine demande du joueur. Si la case d'arrivée est atteinte, l'extension F-04 attribue les étoiles (RM-02).
* **En cas d'échec** : Si le programme est vide, déjà terminé ou si le robot est sur la case d'arrivée, aucun déplacement n'est effectué. En cas de collision (RM-06), de sortie de grille (RM-01) ou de bloc invalide, l'exécution s'arrête et l'extension F-04 informe le joueur de manière neutre (ENF-03).

### Scénario nominal

1. Le joueur déclenche l'exécution d'une étape (« Pas suivant », EF-03.2, RM-03).
2. Le système identifie la prochaine action élémentaire à exécuter dans l'ordre du programme (en dépliant un bloc « Répéter » ou en évaluant la condition d'un bloc « Si … devant / Sinon » si nécessaire ; RM-04, EF-03.7).
3. Le système met visuellement en évidence le bloc correspondant (EF-03.6) et exécute cette unique action (avancer, tourner à gauche ou à droite, ramasser une gemme ; EF-03.3 à EF-03.5, RM-07) sans correction automatique (ENF-02).
4. Le système met à jour l'affichage du plateau et l'état de la tentative (D-04), puis fait avancer l'indicateur de progression lorsque l'instruction ou le bloc courant est terminé. Le système s'arrête ensuite en attente de l'appui suivant.

### Scénarios alternatifs

* **1.a. Programme vide** : à l'étape 1, le programme ne contient aucune instruction (CA-03.4). Le système n'effectue aucun déplacement et le cas d'utilisation s'arrête immédiatement.
* **1.b. Fin du programme atteinte** : à l'étape 1, toutes les instructions ont déjà été exécutées. Aucune action n'est effectuée ; le cas d'utilisation s'arrête immédiatement.
* **1.c. Robot déjà sur la case d'arrivée** : à l'étape 1, le robot se trouve déjà sur la case d'arrivée (RM-08). Aucune action n'est effectuée ; le cas d'utilisation s'arrête immédiatement.
* **2.a. Branche conditionnelle vide** : à l'étape 2, la branche « Si » ou « Sinon » retenue ne contient aucune instruction (EF-03.7). Le système passe à l'instruction suivante sans erreur ni déplacement.
* **2.b. Bloc invalide (ex. bloc « Répéter » vide)** : à l'étape 2, un bloc mal formé est détecté (voir F-02, alternative 6.b). Le système interrompt l'exécution, enregistre l'étape d'échec (D-04) et déclenche l'extension F-04.
* **3.a. Collision avec un mur** : à l'étape 3, l'action « Avancer » dirige le robot vers un mur (RM-06, D-01.4). Le système interrompt l'exécution, enregistre l'erreur et l'étape (D-04) et déclenche l'extension F-04.
* **3.b. Sortie des limites de la grille** : à l'étape 3, l'action « Avancer » tente de faire sortir le robot de la grille (RM-01, D-01.1). Le système interrompt l'exécution, enregistre l'erreur et l'étape (D-04) et déclenche l'extension F-04.
* **4.a. Case d'arrivée atteinte** : à l'étape 4, l'action amène le robot sur la case d'arrivée (RM-08). L'exécution s'arrête immédiatement et l'extension F-04 attribue les étoiles (RM-02).

### Traçabilité

* **Exigences couvertes** : EF-03.2 à EF-03.7 (critères d'acceptation CA-03.1 à CA-03.5).
* **Règles métier appliquées** : RM-01, RM-02 (via F-04), RM-03, RM-04, RM-06, RM-07 et RM-08.
* **Exigences non fonctionnelles liées** : ENF-02 et ENF-03.
* **Données impliquées** : D-01.1 à D-01.5 (lecture), D-03 Programmes (lecture), D-04 Tentatives / Essais (écriture).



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