# Attention ce diagramme de classe peut-être changer tout au long du projet !!!

```mermaid
classDiagram

    class Level {
        - title : str
        - grid : Grid
        - start_position : Position
        - arrival_position : Position
        - allowed_instructions : dico[Instructions_type]
        - instructions_count : int
        - max_instructions : int
        - reference_solution_instructions : int
        - gems_count : int
        - walls_count : int
        + is_position_valid(position : Position) : bool
    }

    class Position {
        - row : int
        - column : int
        + get_row() : int
        + get_column() : int
    }

    class Grid {
        - width : int
        - height : int
        + get_init_grid() : list
        + set_element_position() : str
    }

    class Cell {
        - position : Position
        - type : dico[dico_type_cells]
        + get_type() : dico_type_cells
    }

    class GameInterface {
        - level_name : Level
        + display_grid() : void
        + display_level() : void
        + get_grid() : void
    }

    class LevelResult {
        - title : Level
        - completed : bool
        - instructions_count : int
        - stars_count : int
        + calculate_start(reference_solution_instructions : Level)
    }

    class Player {
        - pseudonyme : str
        - results : list
        + record_result(result : LevelResult) : bool
        + get_result_for_level(level : Level) : LevelResult
    }

    class Program {
        - instruction_name : list[instructions_type]
        - failed_step : int
        - current_step : int
        - error_message : str
        + add_instruction(instruction_name : instruction_type, level_name : Level) : bool
        + remove_instruction(instruction_name, level_name : Level) : bool
        + move_instruction(from_instruction_name : str, to_instruction_name : str) : bool
        + count_instruction() : int
        + run_all() : bool
        + run_step_by_step() : bool
        + reached() : bool
    }

    class Instruction {
        - type : dico[instructions_type]
        - repeat_count : int
        - children_instructions : dico[instructions_type]
    }

    class Robot {
        - current_position : Position
        - direction : dico[dico_direction]
        + move_forward() : void
        + turn_left() : void
        + turn_right() : void
        + collect_gems(type_cells : dico_type_cells)
    }

    class instructions_type["dico{instructions_type}"] {
        <<enumeration>>
        - forward : soon ...
        - turn_right : ➡️
        - turn_left : ⬅️
        - collect : 🖐🏼
        - repeat : 🔄
    }

    class dico_direction["dico{dico_direction}"] {
        <<enumeration>>
        - up : ⬆
        - down : ⬇
        - right : ➡
        - left : ⬅
    }

    class dico_type_cells["dico{dico_type_cells}"] {
        <<enumeration>>
        - wall : 🪨
        - gem : ▪
        - robot : 🤖
        - arrival : 📍
        - empty : _
    }

    Position "1" ..> "1" Level : utilise
    Level "1" ..> "1" Grid : possède
    Cell "1" ..> "1" Position : possède
    Grid "1" ..> "25..100" Cell : contient
    GameInterface "1" ..> "1" Level : affichage du niveau
    LevelResult "0..*" ..> "1" Level : attribuer
    Player "0..1" o-- "0..*" LevelResult : sauvegarde
    Level "1" -- "1" Program
    Program "1" -- "1" Robot : commande le robot
    Instruction "1..*" ..> "0..*" Program : contient dans l'ordre
    Instruction "0..1" *-- "0..*" Instruction : sous instruction dans un repeat
```

## Conventions
 
- Noms de classes(**PascalCase**), Noms des attributs et méthodes en anglais (**snake_case**) -> textes des relations et justifications en français.
- Visibilité : `-` privé (tous les attributs), `+` public (toutes les méthodes).
- Types notés à la façon de Python : `str`, `int`, `bool`, `list` etc...
- `<<enumeration>>` : ensemble de valeurs. 

## Vue d'ensemble
 
Le diagramme s'organise autour de deux ensembles. Le premier décrit le **niveau** : un `Level` possède une `Grid`, qui contient des `Cell`, chacune repérée par une `Position`  le niveau définit aussi la position de départ et la position d'arrivée du robot. Le second décrit la construction du program : l'enfant construit un `Program`, composé d'`Instruction`, qui commande le `Robot` sur le niveau , le `Joueur` sauvegarde un `LevelResult` pour chaque niveau joué. `GameInterface` affiche le niveau (en console pour le MVP).