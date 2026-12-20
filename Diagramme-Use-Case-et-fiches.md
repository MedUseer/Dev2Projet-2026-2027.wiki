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
| v0.2 | Maxime |05/12/2026| Modification suivant le feedback | Aide à la redaction: Reformulation des phrases par Claude (Anthropic) Opus 5.5 |
| v1.0 | Maxime | 20/12/2026 | Vérification avec la grille d'évaluation et le code final (`GameInterface`, `player_presenter`, `Program`) : préconditions et postconditions vérifiables, ajout des blocs « Répéter » et « Si … devant / Sinon » (EF-02.5, EF-02.6), alternatives rattachées à leur étape avec retour, correction des cas « programme vide », « Répéter vide » et « trop d'instructions », ajout des écarts avec le CdC | Vérification et reformulation par Claude (Anthropic) Opus 5.5 |

### Résumé

Le joueur assemble, organise et modifie, par glisser-déposer, la suite de blocs d'instructions qui déplacera le robot sur la grille.

### Acteurs

* **Acteur principal** : Joueur
* **Acteurs secondaires** : Aucun

### Préconditions

* Le niveau est affiché à l'écran (F-01) : la zone « instructions autorisées » contient uniquement les blocs autorisés du niveau (D-01.6).
* La zone « programme » contient au moins un emplacement vide.

### Postconditions

* **En cas de succès** : la zone « programme » contient les blocs déposés par le joueur, dans l'ordre choisi. Au lancement, `get_instructions()` retourne la liste correspondante, par exemple `["a", [3, "a", "d"], ["mur", ["g"], ["a"]]]` (D-03).
* **En cas d'échec** : la zone « programme » est inchangée (le bloc relâché au mauvais endroit n'est pas ajouté), ou le programme est conservé mais pas exécuté (programme vide ou trop d'instructions).

### Scénario nominal

1. Le système affiche les blocs autorisés du niveau dans la zone « instructions autorisées » (RM-04, EF-01.5, D-01.6).
2. Le joueur maintient le clic gauche sur un bloc autorisé et le fait glisser ; une copie du bloc suit la souris.
3. Le joueur relâche le bloc sur un emplacement vide de la zone « programme » (EF-02.1).
4. Le système place le bloc dans cet emplacement. Si c'était le dernier emplacement, il ajoute un nouvel emplacement vide en dessous : l'ordre des blocs de haut en bas est l'ordre d'exécution (RM-03, EF-02.4).
5. Le joueur répète les étapes 2 à 4 jusqu'à ce que son programme soit complet.
6. Le joueur lance l'exécution (F-03). Le système lit les blocs de haut en bas (`get_instructions()`), compte les instructions (`count_instructions()`) et met à jour le compteur « instructions en cours x/max » (EF-01.6).

### Scénarios alternatifs

* **3.a. Bloc relâché en dehors d'une zone de dépôt** : à l'étape 3, le joueur relâche le bloc ailleurs que sur un emplacement de la zone « programme » ou de l'intérieur d'un bloc « Répéter » ou « Si ». Le système supprime la copie et n'ajoute rien : le programme reste inchangé. Retour à l'étape 2.
* **3.b. Emplacement déjà occupé** : à l'étape 3, le joueur relâche le bloc sur un emplacement qui contient déjà un bloc (un seul bloc par emplacement). Le système supprime la copie et n'ajoute rien. Retour à l'étape 2.
* **4.a. Bloc « Répéter »** : à l'étape 4, le bloc déposé est « Répéter » (RM-04). Le système crée un bloc avec un compteur (de 1 à 99, valeur 1 par défaut) et une zone intérieure vide. Le joueur choisit le nombre de répétitions et dépose des blocs dans la zone intérieure en reprenant les étapes 2 à 4 (EF-02.5, CA-02.3). Une valeur qui n'est pas un nombre est lue comme 1. Retour à l'étape 5.
* **4.b. Bloc « Si … devant / Sinon »** : à l'étape 4, le bloc déposé est « Si … devant / Sinon » (RM-04). Le système crée un bloc avec une liste de conditions (« gemme » par défaut, ou « mur »), une zone « Si » et une zone « Sinon ». Le joueur choisit la condition et dépose des blocs dans chaque zone en reprenant les étapes 2 à 4 (EF-02.6). Les blocs « Répéter » et « Si » peuvent être placés l'un dans l'autre (CA-02.5). Retour à l'étape 5.
* **5.a. Supprimer un bloc** : à l'étape 5, le joueur fait un clic droit sur un bloc du programme (sur le titre pour un bloc « Répéter » ou « Si »). Le système supprime ce bloc avec tout son contenu ; son emplacement redevient vide et les autres blocs gardent leur position (EF-02.3, CA-02.2). Retour à l'étape 5.
* **5.b. Déplacer un bloc** : à l'étape 5, le joueur veut changer la place d'un bloc (EF-02.2). Un bloc du programme ne peut pas être glissé directement : le joueur le supprime (5.a) puis dépose le même bloc à la nouvelle place, par exemple dans l'emplacement resté vide. Retour à l'étape 2.
* **6.a. Programme vide** : à l'étape 6, la zone « programme » ne contient aucun bloc. `get_instructions()` retourne `[]`, le système ne lance rien et n'affiche aucun message ; le robot ne bouge pas (CA-03.4). Retour à l'étape 2.
* **6.b. Trop d'instructions** : à l'étape 6, le nombre d'instructions dépasse le maximum du niveau (D-01.7). Le système affiche « Ton programme dépasse la limite de {max} instructions. » et n'exécute pas le programme, qui reste inchangé. Retour à l'étape 5 pour supprimer des blocs (5.a).
* **6.c. Bloc « Répéter » vide** : à l'étape 6, un bloc « Répéter » ne contient aucune instruction. Il est transmis sous la forme `[nombre_de_répétitions]` et compte pour 1 instruction ; à l'exécution, il est ignoré sans message d'erreur et le robot ne bouge pas pour ce bloc (F-03). Le cas d'utilisation se poursuit normalement.

### Traçabilité

* **Exigences couvertes** : EF-02.1 à EF-02.6,EF-01.5 et EF-01.6.
* **Règles métier appliquées** : RM-03 et RM-04.
* **Exigences non fonctionnelles liées** : ENF-01 et ENF-04.
* **Données impliquées** : D-01.6 et D-01.7, D-03 Programmes.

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