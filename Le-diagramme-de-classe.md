# Attention ce diagramme de classe peut-être changer tout au long du projet !!!

> **Note sur l'utilisation de l'IA :** l'IA a été utilisé uniquement pour la formulation et la correction des phrases.

```mermaid
classDiagram
 
    class Level {
        - title : str
        - grid : Grid
        - start_position : Position
        - arrival_position : Position
        - allowed_instructions : dico[instructions_type]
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
        - title : str
        - completed : bool
        - instructions_count : int
        - stars_count : int
        + calculate_stars(reference_solution_instructions : Level)
    }
 
    class Player {
        - pseudonyme : str
        - results : list
        + record_result(result : LevelResult) : bool
        + get_result_for_level(level : Level) : LevelResult
    }
 
    class Program {
        - instructions : list[Instruction]
        - failed_step : int
        - current_step : int
        - error_message : str
        + add_instruction(instruction_name : instructions_type, level_name : Level) : bool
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
        - children_instructions : list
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
 
    %% Composition (losange plein)
    Instruction "0..1" *-- "1..*" Instruction : sous instruction dans un repeat
 
    %% Agrégation (losange vide)
    Player "0..1" o-- "0..*" LevelResult : sauvegarde
 
    %% Associations (trait plein)
    Level "1" --> "1" Grid : possède
    Level "1" --> "1" Position : départ / arrivée
    Cell "1" --> "1" Position : possède
    Robot "1" --> "1" Position : position actuelle
    GameInterface "1" --> "1" Level : affichage du niveau
    Level "1" -- "1" Program
    Program "1" -- "1" Robot : commande le robot
    Program "0..*" --> "1..*" Instruction : contient dans l'ordre
 
    %% Dépendances (pointillés, sans multiplicité)
    Grid ..> Cell : contient
    LevelResult ..> Level : attribuer
```


## Conventions
 
- Noms de classes(**PascalCase**), Noms des attributs et méthodes en anglais (**snake_case**) -> textes des relations et justifications en français.
- Visibilité : `-` privé (tous les attributs), `+` public (toutes les méthodes).
- Types notés à la façon de Python : `str`, `int`, `bool`, `list` etc...
- `<<enumeration>>` : ensemble de valeurs. 

## Vue d'ensemble
 
Le diagramme s'organise autour de deux ensembles. Le premier décrit le **niveau** : un `Level` possède une `Grid`, qui contient des `Cell`, chacune repérée par une `Position`  le niveau définit aussi la position de départ et la position d'arrivée du robot. Le second décrit la construction du program : l'enfant construit un `Program`, composé d'`Instruction`, qui commande le `Robot` sur le niveau , le `Joueur` sauvegarde un `LevelResult` pour chaque niveau joué. `GameInterface` affiche le niveau (en console pour le MVP).


## Description des classes
 
| Classe | Rôle | Attributs principaux | Méthodes principales |
|---|---|---|---|
| `Level` | Regroupe les informations propres à un niveau : son titre,sa grille,le départ,l'arrivée, les instructions autorisée, le nombre de gemmes et de murs etc... | `title`, `grid`, `start_position`, `arrival_position`, `allowed_instructions`, `instructions_count`, `max_instructions`, `reference_solution_instructions`, `gems_count`, `walls_count` | `is_position_valid(position)` : indique si une position est utilisable (dans la grille et sans mur) |
| `Position` | Représente une coordonnées avec une ligne et une colonne | `row`, `column` | `get_row()`, `get_column()` |
| `Grid` | Gère les dimensions du plateau de jeu et permet de retrouver les cases. | `width`, `height` | `get_init_grid()` : construit la grille initiale ; `set_element_position()` : place un élément (mur, gemme, robot, arrivée) |
| `Cell` | Représente une case et son type(contenu) : gemmes,murs,arrivée,départ ou vide | `position`, `type` | `get_type()` |
 
**Descripton :** `Level` regroupe tout ce qu'il faut pour jouer.Les instructions autorisées (`allowed_instructions`), le nombre maximal d'instructions (`max_instructions`) et le nombre d'instructions de la solution de référence de la prof (`reference_solution_instructions`). Les compteurs `gems_count` et `walls_count` donnent directement le nombre de gemmes à ramasser et de murs présents et cela permet par la suite de permettre à celui ou celle qui créer le jeu de placer ex. 4 gemmes ou 3 murs.
 
### Le programme de l'enfant
 
| Classe | Rôle | Attributs principaux | Méthodes principales |
|---|---|---|---|
| `Program` | Stocke les instructions du programme dans leur ordre d'éxécution et contrôle le nombre d'instruction | `instructions` (liste d'objets `Instruction`), `current_step`, `failed_step`, `error_message` | `add_instruction()`, `remove_instruction()`, `move_instruction()`, `count_instruction()`, `run_all()`, `run_step_by_step()`, `reached()` |
| `Instruction` | Une instruction du programme. Elle peut en contenir d'autres si il s'agit d'un `repeat`. | `type`, `repeat_count`, `children_instructions` | **NON** |

**Descripton :** `Program` gère à la fois la **construction** du programme (ajout, suppression, déplacement, comptage) et son **exécution**, soit en une fois (`run_all`), soit pas à pas (`run_step_by_step`). Les attributs `current_step`, `failed_step` et `error_message` permettent d'indiquer à l'enfant où l'exécution s'est arrêtée et pourquoi. La méthode `reached()` indique si le robot a atteint l'arrivée.
 
### Le robot
 
| Classe | Rôle | Attributs principaux | Méthodes principales |
|---|---|---|---|
| `Robot` | Représente le robot pendant l'exécution, avec sa positon.| `current_position`, `direction` | `move_forward()`, `turn_left()`, `turn_right()`, `collect_gems(type_cells)` |
 
**Descripton :** Le robot ne connaît pas le programme : il se contente d'exécuter les actions qu'on lui demande. C'est `Program` qui le commande.
 
### La progression du joueur
 
| Classe | Rôle | Attributs principaux | Méthodes principales |
|---|---|---|---|
| `LevelResult` | Le résultat obtenu sur un niveau. | `title`, `completed`, `instructions_count`, `stars_count` | `calculate_stars()` : attribue les étoiles en comparant le programme à la solution de référence du niveau |
| `Player` | Permet d'identifié l'enfant par son pseudonyme et de suavegarder ses résultats pour un niveau donnée. | `pseudonyme`, `results` | `record_result(result)`, `get_result_for_level(level)` |
 
### L'affichage
 
| Classe | Rôle | Attributs principaux | Méthodes principales |
|---|---|---|---|
| `GameInterface` | L'interface du MVP : l'affichage console. | `level_name` | `display_grid()`, `display_level()`, `get_grid()` |
 
Isoler l'affichage dans `GameInterface` garde le domaine indépendant de l'écran : si on remplace plus tard la console par une interface graphique, seule cette classe changera.

---


## Les dépendances
  
| Dépendance | Justification |
|---|---|
| `LevelResult` utilise `Level` (« attribuer ») | Pour attribuer les étoiles, `calculate_stars()` reçoit le niveau en paramètre et compare le nombre d'instructions utilisées à `reference_solution_instructions`. Le résultat n'a pas besoin de garder le niveau : il ne conserve que le titre et son score. |
| `Grid` utilise `Cell` (« contient ») | `get_init_grid()` fabrique les cases du plateau et les renvoie sous forme de liste ; `Grid` ne les conserve pas comme attribut. Une grille compte entre 25 cases minimum et 100 cases maximum, soit de 5×5 à 10×10 |
| `Robot` utilise `dico_type_cells` | `collect_gems()` reçoit en paramètre le type de la case sur laquelle se trouve le robot, pour savoir s'il y a une gemme à ramasser. |
| `Level` utilise `Position` | `is_position_valid()` reçoit une position en paramètre et renvoie un booléen pour dire si oui ou non la position est valide. Elle n'est pas conservée par cette méthode (en plus de l'association vers les positions de départ et d'arrivée). |
 
---


## Les compositions

 
| Relation | Multiplicités | Justification | En python |
|---|---|---|---|
| `Instruction` contient `Instruction` (**sous-instruction dans un repeat**) | 0..1 / 1..* | Une instruction `repeat` contient les instructions à répéter. Une sous-instruction n'a de sens que dans le `repeat` qui la contient : elle n'est jamais partagée et disparaît avec lui. Un `repeat` contient au moins une sous-instruction (1..*), sinon il ne ferait rien. Une instruction simple (avancer, tourner, ramasser) n'en contient aucune. Une instruction peut appartenir à aucun ou plusieurs appartient `repeat` (0..1) ; | Liste `__children_instructions` créée dans le constructeur, alimentée par une méthode d'ajout. | 
---

 
## L'agrégation
 
| Relation | Multiplicités | Justification | En python |
|---|---|---|---|
| `Player` regroupe `LevelResult` (**sauvegarde**) | 0..* / 0..1 | Un joueur sauvegarde le résultat de chaque niveau joué. Un nouveau joueur n'a aucun résultat, d'où 0..*. Le résultat est calculé en fin de partie, **en dehors** du joueur, puis transmis par `record_result()` : la partie est créée à l'extérieur du tout. Avant d'être enregistré, un résultat n'appartient encore à aucun joueur, d'où 0..1 de ce côté. | Liste `__results` initialement vide, alimentée par `record_result(result)`. |
 
---


## Les associations simples
 
| Relation | Multiplicités | Justification | En python |
|---|---|---|---|
| `Level` → `Grid` (« possède ») | 1 / 1 | Un niveau possède exactement une grille, et une grille décrit un seul niveau. Le niveau doit connaître sa grille pour l'initialiser et pour valider les positions(ex. le départ,l'arrivée et le placement des gemmes et des murs (**gems_count et walls_count**). Elle est obligatoire (1) : un niveau sans grille sa n'a pas de sens. La navigation se fait dans un seul sens : la grille n'a pas besoin de connaître son niveau. | Attribut `__grid`, paramètre obligatoire du constructeur de `Level` (valeur `None` refusée), car on peut pas créer un niveau sans grille. |
| `Level` → `Position` (« départ / arrivée » ; rôles : `start_position`, `arrival_position`) | 1 / 1 par rôle(start_positon et arrival_position) | Un niveau possède une position de départ et une position d'arrivée. Ce sont deux rôles distincts vers la même classe, chacun obligatoire. Une `Position` ne connaît pas le niveau : ce n'est qu'une paire de coordonnées. | Deux attributs `__start_position` et `__arrival_position`, paramètres obligatoires du constructeur. |
| `Cell` → `Position` (« possède ») | 1 / 1 | Chaque case à une position unique sur la grille. La case doit connaître sa position pour être placée sur la grille. | Attribut `__position`, paramètre obligatoire du constructeur de `Cell`. |
| `GameInterface` → `Level` (« affichage du niveau ») | 1 / 1 | L'interface (console) affiche un niveau à la fois. Elle connaît le niveau en cours grâce à (`level_name`) pour pouvoir afficher la grille et les informations du niveau.| Attribut `level_name`, paramètre obligatoire du constructeur. |
| `Level` — `Program` | 1 / 1 | Un programme est écrit pour un niveau précis : c'est le niveau qui fixe les instructions autorisées et leur nombre maximal. Les méthodes d'ajout et de suppression reçoivent d'ailleurs le niveau en paramètre pour vérifier ces règles. | Variable d'instance dans la classe d'où part la navigation, paramètre obligatoire du constructeur. |
| `Robot` → `Position` (« position actuelle ») | 1 / 1 | Le robot connaît la case où il se trouve (`current_position`). | Attribut `__current_position`, paramètre obligatoire du constructeur de `Robot`. |
| `Program` — `Robot` (« commande le robot ») | 1 / 1 | Un programme commande un seul robot, et un robot est commandé par un seul programme. Aucune relation tout-partie : le robot existe indépendamment des instructions qui le font agir. Le programme appelle ses méthodes (`move_forward`, `turn_left`, `turn_right`, `collect_gems`). | Attribut `__robot` dans `Program`, passé au constructeur. |
| `Program` → `Instruction` (« contient dans l'ordre ») | 1..* côté `Instruction` / 0..* côté `Program` | Un programme contient au moins une instruction (1..* ) et l'ordre compte : c'est une liste. Une instruction peut exister avant d'avoir été placée dans un programme (0..*) càd qu'un programme peut doit avoir au minimum 1 instruction sinon il n'y a pas de programme et une instruction peut-être associer à 0 ou plusieurs programme. | Liste d'instructions dans `Program`, alimentée par `add_instruction()` qui lève une exception si la borne `max_instructions` du niveau est atteinte. |
 
---

# Les énumérations
  
| Énumération | Valeurs | Utilisée par |
|---|---|---|
| `instructions_type` | `forward`, `turn_right` (➡️), `turn_left` (⬅️), `collect` (🖐🏼), `repeat` (🔄) | `Instruction.type`, `Level.allowed_instructions`, `Program` |
| `dico_direction` | `up` (⬆), `down` (⬇), `right` (➡), `left` (⬅) | `Robot.direction` |
| `dico_type_cells` | `wall` (🪨), `gem` (▪), `robot` (🤖), `arrival` (📍), `empty` (_) | `Cell.type`, `Robot.collect_gems()` |

**nb:** peut changer !!!
---










