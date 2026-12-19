# Diagramme de séquence — F-01 « Affichage du niveau »

### Auteur: Mehdi
```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant Console as :Console
    participant GameInterface as :GameInterface

    Player->>Console: the player start a level
    Console->>GameInterface: display_level()
    activate GameInterface
    GameInterface-->>Console: level data
    GameInterface->>GameInterface: display_grid()
    GameInterface-->>Console: level grid
    deactivate GameInterface
    Console-->>Player: displays the level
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