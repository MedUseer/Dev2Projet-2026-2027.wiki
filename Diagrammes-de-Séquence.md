# Diagramme de séquence — F-05 « Création d'un niveau »

### Auteur : Mehdi

| Version | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ |
| v0.1 | 05/12/2026 | Version initiale | Mise au format Mermaid et reformulation de certaines phrases par Claude (Anthropic, modèle Opus 5.5) |
| v0.2 | 10/12/2026 | Explications complétées selon la grille d'évaluation | Mise au format Mermaid et reformulation de certaines phrases par Claude (Anthropic, modèle Opus 5.5) |
| v0.3 | 16/12/2026 | Mise à jour selon le code du main | Mise au format Mermaid et reformulation de certaines phrases par Claude (Anthropic, modèle Opus 5.5) |

Le diagramme ci-dessous (au format Mermaid) décrit le cas d'utilisation **F-05 « Outil de création et de paramétrage des niveaux »**, dont l'acteur principal est la formatrice. Il vérifie que l'architecture du projet permet de réaliser ce scénario : chaque message correspond à une méthode, une propriété ou une fonction existante des classes `Level`, `Grid`, `Instruction` et `GameInterface`, ou du présentateur `level_presenter`, telles qu'elles figurent dans le diagramme de classes.

Il illustre aussi la répartition des responsabilités du modèle MVP (Modèle - Vue - Présentateur) : le modèle vérifie les règles métier, la vue affiche, et le présentateur fait le lien entre les deux et avec la formatrice.

## Scénario nominal : création, test et enregistrement d'un niveau

Ce diagramme suit le scénario nominal de F-05 : la formatrice répond aux questions de l'outil une par une, voit le niveau se construire à l'écran, le teste, puis l'enregistre.

**Déroulement.** Le présentateur (`level_presenter`) pose successivement chaque question dans la console : le titre, les dimensions de la grille, la case de départ du robot, la case d'arrivée, les instructions autorisées, le nombre maximal d'instructions, puis la position de chaque gemme et de chaque mur. La formatrice tape sa réponse, que le présentateur récupère et transmet au modèle (`Level`, `Grid` ou `Instruction`), par exemple avec `set_element_grid(row, col, "wall")` pour placer un mur. Si la réponse est valide, le modèle est mis à jour et le présentateur demande à la vue (`GameInterface`) de redessiner la grille avec `create_grid_main()`. La formatrice voit alors l'élément apparaître immédiatement (EF-05.13). Si la réponse est invalide, le modèle lève une exception, que le présentateur attrape pour afficher un message explicatif et reposer la même question (EF-05.12).

Une fois toutes les informations saisies, la formatrice **teste son niveau** dans la même fenêtre : elle construit un programme et le lance avec les boutons d'exécution (`send_and_run()`), et peut recommencer avec `restart_level()`. Le premier test réussi, puis chaque test réussi avec moins d'instructions, fixe le nombre d'instructions de la solution de référence (`Level.reference_solution_instructions_count`), qui sert au calcul des étoiles (RM-02). Ce test relève de F-06 et n'est pas détaillé dans ce diagramme.

Enfin, la formatrice clique sur le bouton « enregistrer le niveau » de la vue, qui appelle `record_level()`. Le présentateur vérifie que le niveau est complet, qu'il a été réussi au moins une fois en test, et qu'aucun niveau ne porte déjà ce titre, puis il ajoute le niveau au fichier `level_record.json` (EF-05.14).

## Correspondance entre les messages et le code

Le diagramme utilise des messages génériques pour rester lisible. Le tableau ci-dessous indique, pour chaque message, la méthode réelle appelée dans le code de la branche `main`, avec ses paramètres et son retour, telle qu'elle figure dans le diagramme de classes.

| N° | Message du diagramme | Méthode réelle (paramètres → retour) |
|---|---|---|
| 1 | `input(question)` | `input("Titre du niveau : ")`, `input("Dimensions pour la grille (ex. 5x5) : ")`, `input("Position de départ du robot (ex. 2,2) : ")`, etc. → `str` |
| 4 | `answer` | réponse découpée par `utils.parsing(element, spliter)` → `tuple` (`(height, width)` ou `(row, col)`) |
| 5 | `update the level` | selon la question : `Level.title(value)` ; `Grid(height, width)` puis `Grid.init_grid()` ; `Grid.set_element_grid(row, col, type_cell)` avec `type_cell` valant `"up"` (le robot, orienté vers le haut), `"arrival"`, `"gem"` ou `"wall"` ; `Instruction.add_instructions(instruction)` puis `Level.allowed_instructions(value)` ; `Level.max_instructions(value)` ; `Grid.get_count_cell_available("empty")` → `int` |
| 6 | `raise an exception` | exception levée par le modèle (voir les cas d'échec ci-dessous) |
| 9 | `level updated` | `Level.grid(value)` avec `grid.grid` |
| 10 | `window.after(0, create_grid_main, grid)` | `GameInterface.create_grid_main(grid, mode)` ; pour les autres questions : `create_header(title, True, record_level, max_instructions)` et `create_instructions_allowed_main(instructions_allowed)` |
| 13 | `record_level()` | `level_presenter.record_level()` → `None` |
| 14-15 | `check the level` / `initial_grid, reference_count` | lecture de `initial_grid` (grille initiale, sans les déplacements du test) et de `reference_count` (nombre d'instructions du meilleur test réussi) |
| 18 | `read data/level_record.json` | `json.loads()` → liste des niveaux déjà enregistrés, pour vérifier le titre |
| 21-22 | `read the level data` / `level data` | `utils.construct_dico(name_mangling_format)` appliqué à `current_level.__dict__` → `dict` |
| 23 | `write the level in level_record.json` | `json.dumps(data_level)` écrit dans `data/level_record.json` |

## Cas d'échec représentés par les fragments `alt`

### Pendant la saisie (fragment `alt invalid answer`)

Chaque cas correspond à une règle du cahier des charges et à une exception levée par le code :

| Cas d'échec | Règle | Exception levée | Réaction du présentateur |
|---|---|---|---|
| Dimensions hors de 5 à 10 | RM-01 | `HeightGridDimensionsError`, `WidthGridDimensionsError` | message, puis la question est reposée |
| Valeur non numérique pour une position ou un nombre | EF-05.12 | `ValueError` | message, puis la question est reposée |
| Position en dehors de la grille ou négative | RM-01 | `RowPositionError`, `ColPositionError`, `NegativeValueError` | message, puis la question est reposée |
| Case déjà occupée | RM-05 | `NotAllowedPosition` | message, puis la question est reposée |
| Instruction autorisée inconnue | RM-04 | `NotAllowedDomainError` | message, puis la question est reposée |
| Nombre maximal d'instructions inférieur ou égal à 0 | EF-05.6 | `NegativeValueError` | message, puis la question est reposée |
| Plus de gemmes ou de murs que de cases libres | EF-05.11 | `NotAvailableCell` | message, aucun élément de ce type n'est placé |

### Pendant l'enregistrement (fragment `alt` de la partie 2)

| Cas d'échec | Règle | Condition vérifiée | Réaction du présentateur |
|---|---|---|---|
| Niveau pas encore terminé | EF-05.14 | `initial_grid is None` | message « Le niveau n'est pas encore terminé », rien n'est enregistré |
| Niveau jamais réussi en test | RM-02, F-06 | `reference_count is None` | message « Réussis ton niveau au moins une fois avant de l'enregistrer », rien n'est enregistré |
| Titre déjà utilisé | D-01 | un niveau de `level_record.json` porte le même titre | message « Un niveau avec ce titre existe déjà », rien n'est enregistré |

## Justification des choix

**Participants.** La formatrice est l'acteur principal de F-05, comme dans le diagramme Use Case. La console est représentée à part, car c'est par elle que passent toutes les saisies (`input()`) et tous les messages d'erreur (`print()`) ; ce n'est pas une classe du projet, c'est pourquoi elle n'apparaît pas dans le diagramme de classes. `Level`, `Grid` et `Instruction` sont regroupés en un seul participant « modèle », car le présentateur s'adresse à l'un ou à l'autre selon la question, et ils jouent le même rôle dans ce scénario : stocker le niveau et vérifier les règles métier.

**Fragment `loop`.** Toutes les questions suivent la même séquence : question, réponse, mise à jour du modèle, puis affichage ou message d'erreur. Une seule boucle les représente toutes, plutôt que de répéter huit fois les mêmes messages. Dans le code, chaque question est posée dans sa propre boucle `while True` : une saisie refusée ne fait reposer que la question en cours, et les éléments déjà placés restent sur la grille.

**Fragments `alt`.** Le premier distingue les deux issues de chaque saisie : la réponse est refusée par le modèle, ou elle est acceptée et affichée. Le second distingue les deux issues de l'enregistrement : le niveau est refusé (incomplet, jamais réussi, ou titre déjà utilisé), ou il est enregistré. Le détail des cas est donné dans les tableaux ci-dessus.

**Le modèle vérifie, le présentateur réagit.** Chaque règle métier est vérifiée par la classe qui détient l'information : `Grid` refuse des dimensions hors de 5 à 10 (RM-01) ou une case déjà occupée (RM-05), `Instruction` refuse une instruction inconnue (RM-04), et `Level` refuse un nombre maximal d'instructions inférieur ou égal à 0. Chaque refus est signalé par une exception personnalisée du fichier `ErrorManage.py`. Le présentateur ne refait pas ces vérifications : il attrape les exceptions avec `try / except` et décide quoi dire à la formatrice. *Alternative écartée* : vérifier les règles dans le présentateur. Elle a été écartée, car une même règle (par exemple RM-05) aurait dû être recopiée à chaque endroit où l'on place un élément, et le modèle aurait pu être mis dans un état invalide par un autre appelant.

**Enregistrement conditionné au test.** Un niveau ne peut être enregistré qu'après avoir été réussi au moins une fois. Cela garantit que chaque niveau proposé aux élèves est faisable, et fixe automatiquement la solution de référence utilisée pour les étoiles (RM-02). *Alternative écartée* : demander à la formatrice de saisir elle-même le nombre d'instructions de sa solution. Elle a été écartée, car rien n'aurait garanti que ce nombre corresponde à une solution qui fonctionne réellement.

**La vue n'accède jamais directement au modèle.** C'est le présentateur qui lui transmet la grille à afficher. La vue se contente de dessiner ce qu'on lui donne.

**Deux threads travaillent en parallèle.** La fenêtre Tkinter tourne dans le thread principal (`window.mainloop()`), tandis que `create_level()` s'exécute dans un thread secondaire, car `input()` bloque le programme en attendant la réponse de la formatrice. Le présentateur passe donc par `window.after()` pour demander à la fenêtre de se redessiner. *Alternative écartée* : appeler les méthodes de `GameInterface` directement depuis le thread secondaire. Elle a été écartée, car Tkinter n'est pas prévu pour être manipulé par plusieurs threads, ce qui provoquerait des plantages ou un affichage corrompu.

```mermaid
sequenceDiagram
    autonumber
    actor Trainer as Formatrice
    participant Console as :Console
    participant Presenter as :level_presenter
    participant Model as :Level / :Grid / :Instruction
    participant GameInterface as :GameInterface

    %% 1. Each entry of the level (title, dimensions, start, arrival, instructions, max, gems, walls)
    loop for each information of the level
        Presenter->>Console: input(question)
        Console->>Trainer: ask the question
        Trainer-->>Console: types the answer
        Console-->>Presenter: answer
        Presenter->>Model: update the level (ex. set_element_grid(row, col, "wall"))
        alt invalid answer
            Model-->>Presenter: raise an exception
            Presenter->>Console: print(error message)
            Console-->>Trainer: displays the error and asks again
        else valid answer
            Model-->>Presenter: level updated
            Presenter->>GameInterface: window.after(0, create_grid_main, grid)
            GameInterface-->>Trainer: displays the updated level
        end
    end

    %% 2. Saving the level (after a successful test of the level, F-06)
    Trainer->>GameInterface: clicks on "enregistrer le niveau"
    GameInterface->>Presenter: record_level()
    Presenter->>Presenter: check the level
    Presenter-->>Presenter: initial_grid, reference_count
    alt level not finished or never succeeded in test
        Presenter->>Console: print(error message)
        Console-->>Trainer: displays why the level cannot be saved
    else level ready
        Presenter->>Presenter: read data/level_record.json
        alt title already used
            Presenter->>Console: print("Un niveau avec ce titre existe déjà ...")
            Console-->>Trainer: displays the error
        else new title
            Presenter->>Model: read the level data
            Model-->>Presenter: level data
            Presenter->>Presenter: write the level in level_record.json
            Presenter->>Console: print("enregistrement réussi !!!")
            Console-->>Trainer: confirms the level is saved
        end
    end
```


# Diagramme de séquence — F-02 « Construction du programme »

### auteur: Robin
```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant Console as :Console
    participant Program as :Program

    %% 1. Ajout d'une instruction
    Player->>Console: player add an instruction
    Console->>Program: add_instruction(instruction_type, level)
    activate Program
    Program-->>Console: bool
    deactivate Program
    Console-->>Player: display if it's added or not

    %% 2. Déplacement d'une instruction
    Player->>Console: player move an instruction
    Console->>Program: move_instruction(from_instruction_name, to_instruction_name)
    activate Program
    Program-->>Console: bool
    deactivate Program
    Console-->>Player: display if it's moved or not

    %% 3. Suppression d'une instruction
    Player->>Console: player delete an instruction
    Console->>Program: remove_instruction(instruction_name, level)
    activate Program
    Program-->>Console: bool
    deactivate Program
    Console-->>Player: display if it's removed or not

```
# Diagramme de séquence — F-03 « Exécution du programme »

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v0.1 | Hongkun | 2/11/2026 | Version initiale | Aucune |
| v1.0 | Hongkun | 19/12/2026 |Refonte suite au feedback : suppression de `:Console`, séparation en 3 diagrammes (3a exécution complète, 3b pas à pas, 3c détail interne de `run_step_by_step()`), ajout des appels à `Robot`/`Cell`, des retours de fin d'exécution (`LevelResult`, `result_storage`, fenêtres `GameInterface`), des valeurs booléennes et du texte explicatif | Gemini — détail complet ci-dessous |

## Déclaration d'usage de l'IA

| Élément | Détail |
| ------ | ------ |
| **Outil / Modèle** | Gemini 4 Hydrogen |
| **Date** | 19/12/2026 |
| **Contexte fourni** | fichiers Python du projet (`model/`, `presenter/`, view/`), feedback de l'enseignant et brouillons de textes explicatifs rédigés par l'auteur |
| **Contenu généré par l'IA** | Code Mermaid des diagrammes de séquence (**3a**, **3b** et **3c**) |
| **Prompt(s) utilisé(s)** | 1. *Génération des diagrammes Mermaid* : « Voici le feedback du professeur sur nos diagrammes de séquence, je veux maintenant modifier et améliorer ma partie, c'est-à-dire F-03. » *<br>2. *Relecture / reformulation du texte* |

---

### 1. Diagramme 3a — F-03a « Exécuter le programme » (exécution complète, `run_all()"`)

```mermaid
sequenceDiagram
    autonumber
    actor Joueur
    participant GI as :GameInterface
    participant PP as player_presenter
    participant P as :Program
    participant R as :Robot
    participant L as :Level
    participant LR as :LevelResult
    participant RS as result_storage

    Joueur->>GI: clic sur Exécuter tout
    activate GI
    GI->>GI: send("all")
    GI->>PP: run_callback("all") [send_and_run]
    activate PP

    opt tentative précédente terminée (finished == True)
        PP->>PP: build_level(level_data)
        PP-->>PP: (level, grid)
        PP->>P: reset(level)
        activate P
        P->>L: lire start_position
        activate L
        L-->>P: start_position : tuple
        deactivate L
        P->>R: current_position = start_position
        P->>R: direction = "up"
        P->>R: reset_gems()
        activate R
        R-->>P: None (collected_gems = 0)
        deactivate R
        Note right of P: Réinitialise current_step=0, failed_step=None, vide __pending_actions, conserve instructions
        P-->>PP: None
        deactivate P
        PP->>GI: create_grid_main(grid.grid)
        GI-->>PP: grille réinitialisée
    end

    PP->>GI: get_instructions()
    GI-->>PP: program : list

    alt program vide (CA-03.4)
        Note over PP: Arrêt immédiat, aucune exécution
        PP-->>GI: retour sans action
    else program non vide
        PP->>P: count_instructions(program)
        activate P
        P-->>PP: nb_instructions : int
        deactivate P
        PP->>GI: create_header(title, False, None, max_instructions, nb_instructions)
        GI-->>PP: compteur actualisé

        alt nb_instructions > level.max_instructions
            PP->>GI: show_too_many_instructions(max_instructions)
            GI-->>Joueur: avertissement limite d'instructions dépassée
        else nb_instructions <= level.max_instructions
            PP->>P: set_instructions(program)
            activate P
            P-->>PP: valid : bool (True = enregistrées, False = liste vide)
            deactivate P

            PP->>P: run_all()
            activate P
            loop tant que current_step < len(instructions), sans erreur ni arrivée
                P->>P: run_step_by_step()
                Note over P: Détail interne (dépliage, check_condition, do_action, Robot, Cell) voir Diagramme 3c
                P-->>P: step_ok : bool (True = action réussie ou arrivée, False = erreur ou arrêt)
                alt step_ok == False
                    Note over P: Arrêt immédiat, run_all() retourne False
                else step_ok == True
                    P->>P: reached()
                    P-->>P: is_arrived : bool (True = case sous robot == "arrival")
                    Note over P: Si is_arrived == True, arrêt immédiat et retourne True
                end
            end
            P-->>PP: all_ok : bool (True = fin sans erreur ou arrivée, False = vide ou erreur)
            deactivate P

            PP->>GI: create_grid_main(grid.grid)
            GI-->>PP: grille mise à jour

            PP->>P: reached()
            activate P
            P-->>PP: is_arrived : bool (True = case sous robot == "arrival")
            deactivate P

            alt is_arrived == True (RM-08)
                PP->>LR: LevelResult(title, True, nb_instructions)
                activate LR
                LR-->>PP: result : LevelResult
                PP->>LR: calculate_stars(level)
                LR->>L: lire reference_solution_instructions_count et max_instructions
                activate L
                L-->>LR: seuils du niveau
                deactivate L
                LR-->>PP: stars : int (1, 2 ou 3 étoiles — RM-02)
                deactivate LR

                PP->>RS: save_result(pseudo, result)
                activate RS
                RS->>LR: is_better_than(ancien_result)
                activate LR
                LR-->>RS: is_better : bool (True = plus d'étoiles ou moins d'instructions)
                deactivate LR
                opt premier essai ou is_better == True
                    RS->>LR: to_dict()
                    activate LR
                    LR-->>RS: data : dict
                    deactivate LR
                    Note right of RS: Sauvegarde dans data/player_record.json
                end
                RS-->>PP: None
                deactivate RS

                PP->>GI: show_level_complete(stars)
                GI-->>Joueur: félicitations et étoiles (★)
            else failed_step != None (échec — F-04)
                alt error_message == "Hit a wall !" (RM-06)
                    PP->>GI: show_wall_hit(failed_step + 1)
                    GI-->>Joueur: alerte collision mur + n° étape
                else error_message == "Out of the bounds !" (RM-01)
                    PP->>GI: show_out_of_bounds(failed_step + 1)
                    GI-->>Joueur: alerte sortie de grille + n° étape
                else autre erreur (bloc ou instruction invalide)
                    Note over PP,GI: Non affiché dans le code actuel
                end
            else current_step >= len(instructions)
                PP->>GI: show_not_arrived()
                GI-->>Joueur: message programme terminé sans arrivée
            end
        end
    end

    deactivate PP
    deactivate GI
```

---

### 2. Diagramme 3b — F-03b « Exécuter une étape du programme » (exécution pas à pas, `run_step_by_step()"`)

```mermaid
sequenceDiagram
    autonumber
    actor Joueur
    participant GI as :GameInterface
    participant PP as player_presenter
    participant P as :Program
    participant R as :Robot
    participant L as :Level
    participant LR as :LevelResult
    participant RS as result_storage

    opt EF-03.7 partiel (entre deux pas)
        Joueur->>GI: modifie des blocs dans la zone programme (F-02)
        Note over GI: Pas de bouton Stop dédié dans le code actuel
    end

    Joueur->>GI: clic sur Pas suivant
    activate GI
    GI->>GI: send("step")
    GI->>PP: run_callback("step") [send_and_run]
    activate PP

    opt tentative précédente terminée (finished == True)
        PP->>PP: build_level(level_data)
        PP-->>PP: (level, grid)
        PP->>P: reset(level)
        activate P
        P->>L: lire start_position
        activate L
        L-->>P: start_position : tuple
        deactivate L
        P->>R: current_position = start_position
        P->>R: direction = "up"
        P->>R: reset_gems()
        activate R
        R-->>P: None (collected_gems = 0)
        deactivate R
        P-->>PP: None
        deactivate P
        PP->>GI: create_grid_main(grid.grid)
        GI-->>PP: grille réinitialisée
    end

    PP->>GI: get_instructions()
    GI-->>PP: program : list

    alt program vide (CA-03.4)
        Note over PP: Arrêt immédiat, aucune action exécutée
        PP-->>GI: retour sans action
    else program non vide
        PP->>P: count_instructions(program)
        activate P
        P-->>PP: nb_instructions : int
        deactivate P
        PP->>GI: create_header(title, False, None, max_instructions, nb_instructions)
        GI-->>PP: compteur actualisé

        alt nb_instructions > level.max_instructions
            PP->>GI: show_too_many_instructions(max_instructions)
            GI-->>Joueur: avertissement limite d'instructions dépassée
        else nb_instructions <= level.max_instructions
            PP->>P: set_instructions(program)
            activate P
            P-->>PP: valid : bool (True = enregistrées, False = liste vide)
            deactivate P

            PP->>P: run_step_by_step()
            activate P
            Note over P: Détail interne (dépliage, check_condition, do_action, Robot, Cell) voir Diagramme 3c
            P-->>PP: step_ok : bool (True = 1 action exécutée, bloc vide sauté ou arrivée, False = erreur ou fin)
            deactivate P

            PP->>GI: create_grid_main(grid.grid)
            GI-->>PP: grille mise à jour

            PP->>P: reached()
            activate P
            P-->>PP: is_arrived : bool (True = case sous robot == "arrival")
            deactivate P

            alt is_arrived == True (RM-08)
                PP->>LR: LevelResult(title, True, nb_instructions)
                activate LR
                LR-->>PP: result : LevelResult
                PP->>LR: calculate_stars(level)
                LR->>L: lire reference_solution_instructions_count et max_instructions
                activate L
                L-->>LR: seuils du niveau
                deactivate L
                LR-->>PP: stars : int (1, 2 ou 3 étoiles — RM-02)
                deactivate LR
                PP->>RS: save_result(pseudo, result)
                activate RS
                Note right of RS: Compare avec is_better_than() et écrit data/player_record.json si meilleur
                RS-->>PP: None
                deactivate RS
                PP->>GI: show_level_complete(stars)
                GI-->>Joueur: félicitations et étoiles (★)
            else failed_step != None (échec — F-04)
                alt error_message == "Hit a wall !" (RM-06)
                    PP->>GI: show_wall_hit(failed_step + 1)
                    GI-->>Joueur: alerte collision mur + n° étape
                else error_message == "Out of the bounds !" (RM-01)
                    PP->>GI: show_out_of_bounds(failed_step + 1)
                    GI-->>Joueur: alerte sortie de grille + n° étape
                else autre erreur (bloc ou instruction invalide)
                    Note over PP,GI: Non affiché dans le code actuel
                end
            else current_step >= len(instructions)
                PP->>GI: show_not_arrived()
                GI-->>Joueur: message programme terminé sans arrivée
            else programme toujours en cours
                Note over Joueur,GI: Aucune fenêtre affichée, attente du prochain clic (Pas suivant, Exécuter tout ou modification F-02)
            end
        end
    end

    deactivate PP
    deactivate GI
```

---

### 3. Diagramme 3c — Détail interne de `run_step_by_step()`, `check_condition()` et `do_action()`

```mermaid
sequenceDiagram
    autonumber
    participant PP as player_presenter
    participant P as :Program
    participant L as :Level
    participant C as :Cell
    participant R as :Robot

    PP->>P: run_step_by_step()
    activate P

    Note right of P: Vérifie current_step (int non bool) et robot/level non None (sinon TypeError)
    P->>P: reached()
    P-->>P: is_arrived : bool (True = déjà à l'arrivée)

    alt is_arrived == True ou current_step hors bornes
        Note over P: Aucune modification d'état
        P-->>PP: False (exécution impossible ou déjà terminée)
    else exécution d'une étape valide
        opt __pending_actions est vide
            Note right of P: Empile __instructions[__current_step] dans __pending_actions
        end

        loop tant que __pending_actions[0] est une liste (bloc repeat ou if-else)
            Note right of P: Dépile block = __pending_actions.pop(0)
            alt len(block) == 0
                Note right of P: __error_message = "Invalid block", __failed_step = __current_step, vide __pending_actions
                P-->>PP: False (bloc invalide)
            else block[0] est int (bloc repeat)
                Note right of P: Déplie block[1:] répété block[0] fois en tête de __pending_actions
            else block[0] est str (bloc if-else)
                P->>P: check_condition(condition)
                P->>R: get_next_position()
                activate R
                R-->>P: (next_row, next_col)
                deactivate R
                P->>L: lire grid
                activate L
                L-->>P: grid : list[list[Cell]]
                deactivate L
                opt dans les limites de la grille
                    P->>C: lire type_cell de grid[next_row][next_col]
                    activate C
                    C-->>P: next_type : str
                    deactivate C
                end
                P-->>P: cond_ok : bool (True = case devant == "wall" ou "gem", False = sinon ou hors grille)
                Note right of P: Insère if_actions (si cond_ok) ou else_actions (sinon) en tête de __pending_actions
            else type de bloc inconnu
                Note right of P: __error_message = "Invalid block", __failed_step = __current_step, vide __pending_actions
                P-->>PP: False (bloc invalide)
            end
        end

        alt __pending_actions est vide (bloc ou branche vide)
            Note right of P: __current_step += 1
            P-->>PP: True (étape vide franchie sans erreur)
        else dépile 1 action atomique
            P->>P: do_action(action)

            alt action == "forward"
                P->>R: lire current_position
                activate R
                R-->>P: (old_row, old_col)
                P->>R: get_next_position()
                R-->>P: (next_row, next_col)
                deactivate R
                P->>L: lire grid
                activate L
                L-->>P: grid : list[list[Cell]]
                deactivate L

                alt hors limites de la grille (RM-01)
                    Note right of P: __error_message = "Out of the bounds !", __failed_step = __current_step
                    P-->>P: run_ok : bool (False)
                else case cible == "wall" (RM-06)
                    P->>C: lire type_cell de grid[next_row][next_col]
                    activate C
                    C-->>P: "wall"
                    deactivate C
                    Note right of P: __error_message = "Hit a wall !", __failed_step = __current_step
                    P-->>P: run_ok : bool (False)
                else déplacement valide
                    P->>C: grid[old_row][old_col].type_cell = __cell_under_robot
                    activate C
                    P->>C: lire type_cell de grid[next_row][next_col]
                    C-->>P: saved_type : str (sauvegardé dans __cell_under_robot)
                    P->>R: lire direction
                    activate R
                    R-->>P: dir : str
                    deactivate R
                    P->>C: grid[next_row][next_col].type_cell = dir
                    deactivate C
                    P->>R: move_forward()
                    activate R
                    R-->>P: moved : bool (True = position avancée d'une case)
                    deactivate R
                    P-->>P: run_ok : bool (True)
                end

            else action == "turn_left"
                P->>R: turn_left()
                activate R
                R-->>P: turned : bool (True = pivot de 90° sens antihoraire)
                P->>R: lire current_position et direction
                R-->>P: (row, col), dir
                deactivate R
                P->>C: grid[row][col].type_cell = dir
                activate C
                C-->>P: None
                deactivate C
                P-->>P: run_ok : bool (True)

            else action == "turn_right"
                P->>R: turn_right()
                activate R
                R-->>P: turned : bool (True = pivot de 90° sens horaire)
                P->>R: lire current_position et direction
                R-->>P: (row, col), dir
                deactivate R
                P->>C: grid[row][col].type_cell = dir
                activate C
                C-->>P: None
                deactivate C
                P-->>P: run_ok : bool (True)

            else action == "collect" (RM-07)
                P->>R: collect_gems(__cell_under_robot)
                activate R
                R-->>P: collected : bool (True = gemme ramassée, False = pas de gemme)
                deactivate R
                opt collected == True
                    Note right of P: __cell_under_robot = "empty"
                end
                P-->>P: run_ok : bool (True)

            else action inconnue
                Note right of P: __error_message = "instructions failed", __failed_step = __current_step
                P-->>P: run_ok : bool (False)
            end

            alt run_ok == False
                Note right of P: Vide __pending_actions, __current_step inchangé
                P-->>PP: False (échec de l'action)
            else run_ok == True
                P->>P: reached()
                P-->>P: is_arrived : bool (True = arrivée atteinte)
                alt is_arrived == True
                    Note right of P: Vide __pending_actions, arrêt du bloc en cours
                    P-->>PP: True (arrivée atteinte)
                else pas encore à l'arrivée
                    opt __pending_actions est vide
                        Note right of P: __current_step += 1
                    end
                    P-->>PP: True (action atomique exécutée)
                end
            end
        end
    end

    deactivate P
```

#### Explications et justification des choix de modélisation (F-03)

* **Suppression de `:Console` (alignement MVP) :** les diagrammes utilisent uniquement les classes et modules du diagramme de classes (`GameInterface`, `player_presenter`, `Program`, `Robot`, `Level`, `Cell`, `LevelResult`, `result_storage`). En mode création (`level_presenter`), l'exécution est identique, sans étoiles ni sauvegarde dans `player_record.json`.
* **Découpage en 3 diagrammes :** le joueur lance **soit** l'exécution complète (**3a**), **soit** le pas à pas (**3b**), jamais les deux à la suite. Le **3c** détaille `run_step_by_step()`, `check_condition()` et `do_action()` (file `__pending_actions` pour `repeat` et `if-else`) afin de garder des schémas lisibles.
* **Retours de fin d'exécution (F-04) :** après chaque exécution, la grille est rafraîchie puis `player_presenter` affiche soit la réussite avec étoiles (`calculate_stars()`, `save_result()`, `show_level_complete()`), soit l'erreur à l'étape `failed_step + 1` (mur ou hors grille), soit `show_not_arrived()`. En pas à pas, aucune fenêtre ne s'affiche tant que la tentative continue.
* **Rôle des méthodes de `Robot` :** `Robot` gère son état interne (`get_next_position()`, `move_forward()`, `turn_left()`, `turn_right()`, `collect_gems()`, `reset_gems()`), tandis que `Program` gère les collisions, les limites et `Cell.type_cell` (en mémorisant la case sous le robot via `__cell_under_robot`). `get_direction_symbol()` n'apparaît pas car la vue associe directement les directions à des images.
* **Gestion de EF-03.7 (arrêter pour modifier) :** aucun bouton « Arrêter » dédié n'existe encore dans le code. L'élève peut modifier ses blocs entre deux clics en mode pas à pas, ou relancer après une fin ou une erreur (réinitialisation via `build_level()` et `reset()`).

#### Précision des valeurs de retour booléennes

| Méthode | `True` | `False` |
| :--- | :--- | :--- |
| `Program.set_instructions()` | Instructions parsées et enregistrées | Liste vide |
| `Program.check_condition()` | Case devant = `"wall"` ou `"gem"` | Hors grille, autre type ou condition inconnue |
| `Program.do_action()` | Action exécutée sans erreur | Mur, hors grille ou action inconnue |
| `Program.run_step_by_step()` | 1 action exécutée, étape vide sautée ou arrivée | Déjà à l'arrivée, hors bornes, bloc invalide ou échec |
| `Program.run_all()` | Fin sans erreur ou arrivée atteinte | Liste vide ou erreur d'exécution |
| `Program.reached()` | Robot sur `"arrival"` | Robot ailleurs |
| `Robot.move_forward()` | Position avancée *(toujours `True`)* | - |
| `Robot.turn_left()` / `turn_right()` | Pivot de 90° effectué | Direction invalide |
| `Robot.collect_gems()` | Gemme ramassée (+1) | Pas de gemme sur la case |


# Diagramme de séquence — F-04 « Gestion des essais, des erreurs et des retours neutres »

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v1.0 | Maxime | 20/12/2026 | Version basée sur le code de `main` | Claude (Anthropic) Opus 5.5 — détail ci-dessous |

## Déclaration d'usage de l'IA

| Élément | Détail |
| ------ | ------ |
| **Outil / Modèle** | Claude (Anthropic) Opus 5.5 |
| **Date** | 20/12/2026 |
| **Contexte fourni** | Fichiers Python du projet (`model/`, `presenter/`, `view/`), diagramme de classes du wiki, diagrammes de séquence des coéquipiers et grille d'évaluation |
| **Contenu généré par l'IA** | Code Mermaid et du tableau de correspondance |
| **Vérification par l'auteur** | Chaque message a été comparé à une méthode du diagramme de classes (même nom, mêmes paramètres) et au code de `player_presenter.send_and_run()` et de `result_storage.save_result()` |

---

## Ce que montre ce diagramme

Le diagramme 3a de F-03 (Hongkun) montre **une** exécution complète et le détail de `run_all()`. Ce diagramme-ci montre ce que F-04 ajoute : **la suite des essais** d'un même joueur sur un niveau. L'élève lance un essai, reçoit un retour neutre (mur, sortie de grille, robot non arrivé ou trop d'instructions), corrige son programme et relance ; le niveau est alors remis à zéro avec `reset()`. Quand il réussit, ses étoiles sont calculées et **seul son meilleur résultat est gardé**. Pour rester lisible, le diagramme ne montre que les messages propres à F-04 : le détail de l'exécution est remplacé par une note qui renvoie aux diagrammes 3a et 3b, et l'affichage de la grille et du compteur n'est pas répété.

```mermaid
sequenceDiagram
    autonumber
    actor Joueur
    participant GI as :GameInterface
    participant PP as player_presenter
    participant P as :Program
    participant LR as :LevelResult
    participant RS as result_storage

    loop chaque essai du joueur (EF-04.5, EF-04.6)
        Joueur->>GI: clic sur « Exécution complète » ou « Pas suivant »
        GI->>PP: run_callback(mode)

        opt essai précédent terminé
            PP->>P: reset(level)
            P-->>PP: None (robot au départ, programme gardé)
        end

        PP->>P: count_instructions(program)
        P-->>PP: nb_instructions : int

        alt nb_instructions > max_instructions (D-01.7)
            PP->>GI: show_too_many_instructions(max_instructions)
            GI-->>Joueur: message « trop d'instructions »
        else nombre accepté
            PP->>P: run_all() ou run_step_by_step()
            Note over P: Détail de l'exécution : diagrammes 3a et 3b (F-03)
            P-->>PP: ok : bool

            alt robot arrivé : reached() == True (RM-08)
                PP->>LR: calculate_stars(level)
                LR-->>PP: stars : int (1, 2 ou 3, RM-02)
                PP->>RS: save_result(pseudo, result)
                RS->>LR: is_better_than(old_result)
                LR-->>RS: is_better : bool
                RS-->>PP: None (meilleur résultat gardé)
                PP->>GI: show_level_complete(stars)
                GI-->>Joueur: « Bravo ! » + étoiles
            else mur : error_message == "Hit a wall !" (RM-06)
                PP->>GI: show_wall_hit(failed_step + 1)
                GI-->>Joueur: « Aïe ! » mur + n° de l'étape
            else sortie : error_message == "Out of the bounds !" (RM-01)
                PP->>GI: show_out_of_bounds(failed_step + 1)
                GI-->>Joueur: « Aïe ! » sortie de grille + n° de l'étape
            else programme fini sans arrivée
                PP->>GI: show_not_arrived()
                GI-->>Joueur: « Réessaie ! »
            end
        end
    end
```

---

## Correspondance avec la fiche Use Case F-04 et le code

| N° message | Message | Étape de la fiche F-04 | Code |
|---|---|---|---|
| 1-2 | `run_callback(mode)` | 1. Le joueur lance l'exécution | `GameInterface.send()` → `send_and_run()` |
| 3-4 | `reset(level)` | 5. Le joueur relance un essai | `Program.reset()` |
| 5-6 | `count_instructions(program)` | 1. Le joueur lance l'exécution | `Program.count_instructions()` |
| 7-8 | `show_too_many_instructions(max)` | Alternative « trop d'instructions » (à ajouter dans la fiche) | `GameInterface.show_too_many_instructions()` |
| 9-10 | `run_all()` / `run_step_by_step()` | 2. Le système exécute les instructions | `Program` (détail en F-03) |
| 11-12 | `calculate_stars(level)` | Fin du niveau : attribution des étoiles (EF-04.7, RM-02) | `LevelResult.calculate_stars()` |
| 13-16 | `save_result()`, `is_better_than()` | Fin du niveau : sauvegarde du meilleur résultat (D-02) | `result_storage.save_result()` |
| 17-18 | `show_level_complete(stars)` | 4. Le système affiche le retour au joueur | `GameInterface.show_level_complete()` |
| 19-20 | `show_wall_hit(failed_step + 1)` | 3.a Collision avec un mur | `GameInterface.show_wall_hit()` |
| 21-22 | `show_out_of_bounds(failed_step + 1)` | 3.b Sortie de la grille | `GameInterface.show_out_of_bounds()` |
| 23-24 | `show_not_arrived()` | Alternative « programme fini sans arrivée » (à ajouter dans la fiche) | `GameInterface.show_not_arrived()` |
---

#### Explications et justification des choix de modélisation (F-04)

* **Un fragment `loop` autour de tout le diagramme :** F-04 n'est pas un seul essai mais la **suite des essais** d'un élève (EF-04.5, EF-04.6). La boucle montre que le même `Program` est réutilisé d'un essai à l'autre, ce qui distingue ce diagramme de ceux de F-03.
* **Un fragment `opt` pour la remise à zéro :** `reset()` n'est appelé que si l'essai précédent est terminé (`finished == True`). En pas à pas, tant que l'essai continue, on ne remet rien à zéro. C'est pour cela que ce n'est pas un `alt`.
* **Un fragment `alt` à quatre branches pour le résultat :** un essai se termine d'une seule façon parmi quatre, qui viennent des règles métier : arrivée (RM-08), mur (RM-06), sortie de grille (RM-01) ou programme fini sans arrivée. En pas à pas, tant que le programme n'est pas fini, aucune de ces branches n'est prise et aucun message ne s'affiche.
* **`save_result()` appelle `is_better_than()` :** c'est la partie propre à F-04. Le nouveau résultat n'est enregistré que s'il est meilleur que l'ancien (ou si c'est le premier), donc un essai moins bon ne fait jamais perdre d'étoiles à l'élève (ENF-03). Cela justifie la méthode `is_better_than()` dans `LevelResult` : c'est cette classe qui connaît les étoiles et le nombre d'instructions.
* **`result_storage` est un module, pas un objet :** il n'a pas de `:` devant son nom, comme `player_presenter`. Il garde la lecture et l'écriture du fichier JSON en dehors des classes du domaine.
* **Messages neutres (ENF-03) :** les textes affichés sont ceux du code. Aucun ne contient « Perdu » ou « Game over », et l'étape est donnée en partant de 1 (`failed_step + 1`).

#### Alternatives écartées

* **Créer un nouvel objet `Program` à chaque essai** au lieu d'appeler `reset()` : écarté, car le programme de l'élève (ses instructions) serait perdu, alors que EF-04.5 demande de pouvoir le **modifier** et non le refaire.
* **Afficher le message d'erreur depuis `Program`** (par exemple avec `print()` ou une fenêtre) : écarté, car `Program` est une classe du domaine. Il enregistre seulement `failed_step` et `error_message`. C'est `player_presenter` qui choisit la fenêtre à afficher, ce qui respecte l'architecture MVP.
* **Enregistrer chaque essai réussi dans le fichier** : écarté, car D-02 ne demande que la progression (niveaux réussis et étoiles), et le fichier grossirait à chaque essai.
