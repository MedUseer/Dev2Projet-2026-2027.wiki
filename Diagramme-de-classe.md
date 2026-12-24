# Diagramme de classes

> **Diagramme adapté avec l'IA.** Ce diagramme a été adapté au format mermaid par l'IA Claude (Anthropic), modèle Opus 5.5, le 15 décembre 2026.

```mermaid
%%{init: {'themeVariables': {'noteBkgColor': '#ffffff', 'noteBorderColor': '#888888', 'noteTextColor': '#333333'}}}%%
classDiagram
    direction TB

    %% ===== Model =====
    class Level {
        -__title: str
        -__allowed_instructions: list
        -__max_instructions: int
        -__reference_solution_instructions_count: int
        +start_position: tuple[int, int]
        +arrival_position: tuple[int, int]
        +__init__(title: str = "", grid: list[list] = [[]], allowed_instructions: list = [], max_instructions: int = 1, reference_solution_instructions_count: int = 1) None
        +title() str
        +title(value) None
        +grid() list[list]
        +grid(value: list[list]) None
        +allowed_instructions() list
        +allowed_instructions(value: list) None
        +max_instructions() int
        +max_instructions(value: int) None
        +reference_solution_instructions_count() int
        +reference_solution_instructions_count(value: int) None
        +__repr__() str
    }
    class Grid {
        -__height: int
        -__width: int
        +__init__(height: int = 5, width: int = 5) None
        +height() int
        +width() int
        +grid() list
        +reset_grid() None
        +put_element_at_element_position(row: int, col: int, type_cell: str | None) None
        +get_count_cell_available(cell_type: str) int
    }
    class Cell {
        -__type_cell: str
        +__init__(type_cell: str = "empty") None
        +type_cell() str
        +type_cell(new_type_of_cell: str) None
    }
    class Program {
        -__instructions: list
        -__failed_step: int | None
        -__current_step: int
        -__error_message: str
        -__cell_under_robot: str
        -__pending_actions: list
        +count: int
        +__init__(robot: Robot, level: Level)
        +robot() Robot
        +level() Level
        +instructions() list
        +instructions(new_instructions: list)
        +failed_step()
        +current_step() int
        +current_step(step: int)
        +error_message() str
        +error_message(message: str)
        +set_instructions(game_instructions: list)
        +count_instructions(game_instructions: list) int
        +check_condition(condition: str) bool
        +do_action(action: str) bool
        +run_step_by_step() bool
        +run_all() bool
        +reached() bool
        +reset(new_Level: Level) None
    }
    class Robot {
        -__current_position: tuple[int, int]
        -__direction: str
        -__collected_gems: int
        +__init__(current_position: tuple[int, int], direction: str = "up") None
        +current_position() tuple[int, int]
        +current_position(new_position: tuple[int, int]) None
        +direction() str
        +direction(new_direction: str) None
        +collected_gems() int
        +get_direction_symbol() str
        +get_next_position() tuple[int, int]
        +move_forward() bool
        +turn_left() bool
        +turn_right() bool
        +collect_gems(type_cells: str) bool
        +reset_gems() None
    }
    class Instruction {
        -__allowed_instructions: list
        +__init__() None
        +allowed_instructions() list
        +add_instructions(instruction: str)
    }
    class LevelResult {
        -__title: str
        -__completed: bool
        -__instructions_count: int
        -__stars_count: int
        +__init__(title: str = "", completed: bool = False, instructions_count: int = 0, stars_count: int = 0) None
        +title() str
        +completed() bool
        +completed(value: bool) None
        +instructions_count() int
        +instructions_count(value: int) None
        +stars_count() int
        +calculate_stars(level: Level) int
        +is_better_than(other: LevelResult) bool
        +to_dict() dict
        +from_dict(data: dict)$ LevelResult
    }
    class result_storage {
        <<module>>
        +PLAYER_FILE: str
        -_load_all() dict
        +load_result(pseudo: str, title: str) LevelResult | None
        +save_result(pseudo: str, result: LevelResult) None
    }

    %% ===== View =====
    class GameInterface {
        +window: Tk | Toplevel
        +run_callback: Callable | None
        +font_block: Font
        +font_cell: Font
        +type_cells: dict
        +instructions_match: dict
        +buttons_icons: dict
        +frame_header: Frame
        +frame_main: Frame
        +frame_footer: Frame
        +frame_instructions_allowed: Frame
        +frame_instructions: Frame
        +label_follow_mouse: Label | None
        +__init__() None
        +load_img(name: str) PhotoImage
        +drag_start(event)
        +drag_motion(event)
        +drag_and_drop(event)
        +get_drop_zone(x, y)
        +create_instruction_emplacement(container) None
        +create_instruction_simple(zone, selection: str, text: str) None
        +create_repeat(zone, text: str) None
        +create_if(zone) None
        +create_header(title: str, mode: bool, record_level: str | None = None, max_instructions: int | None = None, count_instructions: int = 0) None
        +create_grid_main(grid: Grid, mode: bool = True) None
        +create_instructions_allowed_main(instructions_allowed: list[str]) None
        +send(mode: str)
        +create_start_program_footer() None
        +get_instructions(zone=None) list
        +show_level_complete(stars: int | None = None) None
        +show_wall_hit(step: int | None = None) None
        +show_out_of_bounds(step: int | None = None) None
        +show_not_arrived() None
        +show_too_many_instructions(maximum: int) None
    }

    %% ===== Presenter =====
    class player_presenter {
        <<module>>
        +ROBOT_CELLS: tuple
        +build_level(level_data: dict) tuple[Level, Grid]
        +start_game(level_data: dict, pseudo: str) None
    }
    class level_presenter {
        <<module>>
        +initial_grid: list[list[str]] | None
        +finished: bool
        +reference_count: int | None
        +record_level() None
        +create_level(interface: GameInterface, level: Level) None
        +restart_level() None
        +send_and_run(mode: str) None
    }

    %% ===== Racine =====
    class utils {
        <<module>>
        +create_thread(reference_function, param1, param2) None
        +parsing(element: str, spliter: str) tuple
        +format_name_mangling_to_export_data(ch: str) str
        +construct_dico(name_mangling_format: dict) dict
    }
    class game {
        <<module>>
        +select_level() None
    }

    %% ===== Compositions =====
    Grid "1" *--> "25..100 -__grid" Cell : contient

    %% ===== Associations =====
    Level "0..1" --> "0..* -__grid" Cell : utilise
    Program "0..1" --> "1 -__robot" Robot : commande
    Program "0..1" --> "1 -__level" Level : s'exécute sur
    level_presenter "1" --> "0..1 current_level" Level : crée
    level_presenter "1" --> "0..1 current_interface" GameInterface : met à jour
    level_presenter "1" --> "0..1 grid" Grid : construit
    level_presenter "1" --> "0..1 robot" Robot : place
    level_presenter "1" --> "0..1 prog" Program : teste

    %% ===== Dépendances =====
    Program ..> Cell : modifie
    Program ..> dico_instructions : traduit avec
    Instruction ..> dico_instructions : vérifie
    Robot ..> DIRECTION_SYMBOLS : consulte
    Cell ..> TYPE_FOR_CELL : vérifie
    LevelResult ..> Level : utilise
    result_storage ..> LevelResult : crée / enregistre
    GameInterface ..> Cell : affiche
    GameInterface ..> level_presenter : appelle
    player_presenter ..> GameInterface : crée
    player_presenter ..> Level : crée
    player_presenter ..> Grid : crée
    player_presenter ..> Robot : crée
    player_presenter ..> Program : crée
    player_presenter ..> LevelResult : crée
    player_presenter ..> result_storage : utilise
    level_presenter ..> player_presenter : utilise
    level_presenter ..> utils : utilise
    level_presenter ..> Instruction : crée
    game ..> player_presenter : lance

    %% ===== Exceptions levées =====
    Level ..> NegativeValueError : lève
    Grid ..> NegativeValueError : lève
    Grid ..> HeightGridDimensionsError : lève
    Grid ..> WidthGridDimensionsError : lève
    Grid ..> RowPositionError : lève
    Grid ..> ColPositionError : lève
    Grid ..> NotAllowedPosition : lève
    Cell ..> NotAllowedDomainError : lève
    Instruction ..> NotAllowedDomainError : lève
    level_presenter ..> NotAvailableCell : lève

    %% ===== Héritage =====
    class Exception
    Exception <|-- NotAllowedDomainError
    Exception <|-- NotAllowedPosition
    Exception <|-- NotAvailableCell
    Exception <|-- NegativeValueError
    Exception <|-- HeightGridDimensionsError
    Exception <|-- WidthGridDimensionsError
    Exception <|-- RowGridDimensionsError
    Exception <|-- ColGridDimensionsError
    Exception <|-- RowPositionError
    Exception <|-- ColPositionError

    %% ===== Énumérations =====
    class dico_instructions {
        <<enumeration>>
        a: forward
        d: turn_right
        g: turn_left
        c: collect
        r: repeat
        s: condition
    }
    class DIRECTION_SYMBOLS {
        <<enumeration>>
        up: ⬆︎
        down: ⬇︎
        right: ➡︎
        left: ⬅︎
    }
    class TYPE_FOR_CELL {
        <<enumeration>>
        None
        gem
        wall
        arrival
        up
        down
        right
        left
    }

    style Level fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Grid fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Cell fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Program fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Robot fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
```

## Légende des éléments non UML :
- Fond bleu : classes centrales du modèle.
- `<<module>>` : fichier Python qui contient des fonctions et des variables globales, sans classe.
- `<<enumeration>>` : ensemble fermé de valeurs. Dans le code, ce sont des dictionnaires ou des listes constantes : `dico_instructions` (`model/Instruction.py`), `Robot.DIRECTION_SYMBOLS` et `TYPE_FOR_CELL` (`model/Cell.py`).
- `-` : attribut privé (`self.__attribut`), `+` : public.
- Méthode sans paramètre (`title()`, `grid()`…) : propriété en lecture (`@property`). La même méthode avec un paramètre (`title(value)`) : son setter.
- Méthode suivie de `$` : méthode statique (`@staticmethod`).
- Types notés en Python : `str`, `int`, `bool`, `list[X]`, `tuple[X, Y]`, `X | None`, `Callable`.
- Rôle d'une association : le nom à côté de la multiplicité est l'attribut de la classe source (`-__robot` = attribut privé `self.__robot`). Il n'est donc pas répété dans la classe.
- Dépendances (pointillés) : sans multiplicité ni rôle, car aucun attribut n'est conservé.
- `Exception` : classe de base des exceptions de Python.

## Explications et justification des choix de modélisation

### Vue d'ensemble

Le code suit une architecture **MVP** (Model – View – Presenter). Le **modèle** s'organise autour du **niveau** : un `Level` contient une grille de `Cell`, construite par `Grid`. Le **programme** de l'enfant (`Program`) s'exécute sur ce niveau et commande le **robot** (`Robot`). Une fois le niveau réussi, un `LevelResult` calcule les étoiles (RM-02) et le module `result_storage` le sauvegarde pour le joueur.

La **vue** (`GameInterface`) affiche la grille et les blocs d'instructions. Elle ne connaît pas le modèle : elle reçoit seulement les cases à afficher. Les **presenters** font le lien : `player_presenter` pour le mode joueur, `level_presenter` pour le mode création de niveau.

Toutes les associations sont navigables dans un seul sens. Le programme connaît le robot et le niveau, mais le robot ne connaît ni le programme ni la grille : c'est `Program` qui vérifie les murs et les bords avant de le faire avancer.

### Les compositions

Une composition est retenue lorsque la partie n'a pas d'existence propre en dehors du tout : elle lui appartient de façon exclusive et disparaît avec lui.

| Relation | Multiplicités | Justification |
|---|---|---|
| `Grid` contient `Cell` (rôle `__grid`) | 1 / 25..100 | Les cases sont créées par `Grid.init_grid()`, qui remplit la grille de cases vides. Une grille fait de 5×5 à 10×10 cases (le constructeur lève `HeightGridDimensionsError` ou `WidthGridDimensionsError` sinon), d'où 25..100. |

### Les associations simples

| Relation | Multiplicités | Justification |
|---|---|---|
| `Level` utilise `Cell` (rôle `__grid`) | 0..1 / 0..* | Le niveau garde la grille de cases pour le jeu. Il ne crée pas les cases : il les reçoit de `Grid` par le setter `grid`. La grille par défaut du constructeur est vide (`[[]]`), d'où 0..*. |
| `Program` commande `Robot` (rôle `__robot`) | 0..1 / 1 | Le robot est un paramètre obligatoire du constructeur de `Program`. Le programme appelle ses méthodes (`move_forward()`, `turn_left()`, `turn_right()`, `collect_gems()`). Le robot existe indépendamment du programme : il n'y a pas de relation tout-partie. |
| `Program` s'exécute sur `Level` (rôle `__level`) | 0..1 / 1 | Le niveau est un paramètre obligatoire du constructeur. Le programme lit et modifie sa grille pendant l'exécution. `reset(new_Level)` remplace le niveau quand on recommence une partie. |
| `level_presenter` crée `Level`, met à jour `GameInterface`, construit `Grid`, place `Robot` et teste `Program` (rôles `current_level`, `current_interface`, `grid`, `robot`, `prog`) | 1 / 0..1 | En mode création, ces objets sont gardés dans des variables globales du module, utilisées ensuite par `send_and_run()`, `restart_level()` et `record_level()`. Elles valent 0..1 car elles n'existent qu'après l'appel de `create_level()`. |

### Les dépendances

Une dépendance (flèche en pointillés) indique qu'une classe utilise une autre de façon temporaire (paramètre, variable locale, objet créé puis transmis), sans la conserver comme attribut. Elle ne porte donc ni multiplicité ni rôle.

| Dépendance | Justification |
|---|---|
| `Program` modifie `Cell` | Pendant l'exécution, `do_action()` change le `type_cell` des cases du niveau pour déplacer le robot sur la grille, et `check_condition()` lit la case devant le robot. |
| `Program` traduit avec `dico_instructions` | `set_instructions()` et `count_instructions()` traduisent les lettres des blocs (`a`, `d`, `g`, `c`, `r`, `s`) en actions. |
| `Robot` consulte `DIRECTION_SYMBOLS` | `get_direction_symbol()` renvoie le symbole de la direction actuelle. |
| `Instruction` vérifie `dico_instructions` | `add_instructions()` refuse une lettre qui n'est pas une clé de `dico_instructions`. |
| `Cell` vérifie `TYPE_FOR_CELL` | Le constructeur et le setter de `type_cell` refusent un type qui n'est pas dans la liste. |
| `LevelResult` utilise `Level` | `calculate_stars()` reçoit le niveau en paramètre et compare le nombre d'instructions à `reference_solution_instructions_count` (RM-02). Le résultat ne garde que le titre. |
| `result_storage` crée / enregistre `LevelResult` | `load_result()` recrée un résultat avec `from_dict()`. `save_result()` l'enregistre avec `to_dict()` s'il est meilleur que l'ancien (`is_better_than()`). |
| `GameInterface` affiche `Cell` | `create_grid_main()` reçoit la liste de cases et affiche l'image ou l'emoji de chaque `type_cell`. |
| `GameInterface` appelle `level_presenter` | En mode création, `send()` appelle `level_presenter.send_and_run()`. En mode joueur, elle appelle `run_callback`, une fonction donnée par `player_presenter`. |
| `player_presenter` crée `GameInterface`, `Level`, `Grid`, `Robot`, `Program`, `LevelResult` | `build_level()` reconstruit le niveau et la grille depuis `level_record.json`. `start_game()` crée l'interface, le robot, le programme, puis le résultat quand le niveau est réussi. |
| `player_presenter` utilise `result_storage` | `start_game()` appelle `save_result()` à la fin d'un niveau réussi. |
| `level_presenter` utilise `player_presenter` | `restart_level()` utilise `build_level()` pour remettre le niveau à zéro. |
| `level_presenter` utilise `utils` | `parsing()` découpe les saisies (`5x5`, `2,2`) et `construct_dico()` prépare l'export JSON. |
| `level_presenter` crée `Instruction` | Dans `create_level()`, un objet `Instruction` est créé en variable locale pour vérifier les instructions autorisées saisies avec `add_instructions()`. Sa liste `allowed_instructions` est ensuite copiée dans le niveau. L'objet `Instruction` n'est pas conservé. |
| `game` lance `player_presenter` | `select_level()` appelle `start_game()` avec le niveau et le pseudo choisis. |
| `Level`, `Grid`, `Cell`, `Instruction` et `level_presenter` lèvent des exceptions | `Level` lève `NegativeValueError`. `Grid` lève `NegativeValueError`, `HeightGridDimensionsError`, `WidthGridDimensionsError`, `RowPositionError`, `ColPositionError` et `NotAllowedPosition`. `Cell` et `Instruction` lèvent `NotAllowedDomainError`. `level_presenter` lève `NotAvailableCell`. |

### L'héritage

Les dix exceptions du fichier `ErrorManage.py` héritent de `Exception`, la classe de base des exceptions de Python. Elles n'ajoutent ni attribut ni méthode : leur nom suffit à décrire l'erreur. Le presenter peut ainsi attraper chaque erreur séparément et afficher un message précis (par exemple « la case est déjà occupée » pour `NotAllowedPosition`).

| Exception | Levée quand… |
|---|---|
| `NegativeValueError` | une valeur est négative ou nulle (`Level`, position dans `Grid`) |
| `HeightGridDimensionsError` / `WidthGridDimensionsError` | la hauteur ou la largeur de la grille n'est pas entre 5 et 10 |
| `RowPositionError` / `ColPositionError` | la ligne ou la colonne est en dehors de la grille |
| `NotAllowedPosition` | la case visée est déjà occupée |
| `NotAllowedDomainError` | le type de case n'est pas dans `TYPE_FOR_CELL` (`Cell`), ou l'instruction n'est pas dans `dico_instructions` (`Instruction`) |
| `NotAvailableCell` | on veut placer plus de gemmes ou de murs qu'il n'y a de cases vides |
| `RowGridDimensionsError` / `ColGridDimensionsError` | définies mais pas utilisées pour l'instant |

### Les énumérations

Les énumérations représentent les ensembles fermés de valeurs du jeu : les instructions (`dico_instructions`), les directions du robot (`DIRECTION_SYMBOLS`) et les types de case (`TYPE_FOR_CELL`). Dans `TYPE_FOR_CELL`, la case du robot est notée par sa direction (`up`, `down`, `right`, `left`).

### Les attributs

- **Encapsulation.** Les attributs du modèle sont privés (`__attribut`) et exposés par des propriétés. Les setters vérifient les valeurs, par exemple `max_instructions` qui lève `NegativeValueError` pour une valeur négative ou nulle.
- **Attributs ajoutés en dehors du constructeur.** `start_position` et `arrival_position` de `Level` sont ajoutés par `build_level()`, et `count` de `Program` est créé par `count_instructions()`.
- **Exécution pas à pas.** `__pending_actions` garde les actions des blocs `repeat` et `si / sinon` dépliés, pour que `run_step_by_step()` les exécute une par une (RM-03). `__cell_under_robot` garde le contenu de la case sous le robot (gemme, arrivée) pour `collect` (RM-07) et `reached()`.
- **Suivi des erreurs.** `__current_step`, `__failed_step` et `__error_message` (`"Hit a wall !"`, `"Out of the bounds !"`) indiquent où et pourquoi l'exécution s'est arrêtée (RM-01, RM-06).