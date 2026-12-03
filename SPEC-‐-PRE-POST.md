# Spécifications et tests unitaires

Cette page présente les différentes spécifications **PRE/POST** des méthodes sélectionnées, ainsi que les tests unitaires associés. Elle permet de définir les conditions d'utilisation de chaque méthode et de vérifier leur bon fonctionnement, y compris dans les cas d'erreur.

---

# 1. Méthode `set_element_position()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Grid`

**Code source :** [Consulter la méthode set_element_position()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/929656ab18ae8d35f4390dc547c52a6dc84e0e1e/src/main.py#L76)

## Spécification PRE/POST

```python
def set_element_position(self, row: int, col: int, new_type: str = "empty") -> str:
    """
    Positionne un élément sur la grille à partir de ses coordonnées.

    PRE:
        - row et col sont des entiers correspondant à des indices
          valides dans les limites de la grille RM-01.
        - La cellule située aux coordonnées (row, col) doit être vide innocupé.
        - new_type doit être est une clé existante dans le dictionnaire
          dico_type_cells.

    POST:
        - Si new_type est différent de "empty", le type de la
          cellule est modifié avec new_type.
        - Si new_type vaut "empty", la cellule n'est pas modifiée.
        - Retourne une chaîne de caractères au format "| valeur |"
          correspondant à la cellule.
    """
```

## Tests unitaires

### 1.1. Validation des coordonnées (`row` et `col`)

**Auteur : Mehdi Ennaciri**

**Contexte :** grille de 5 × 5. Les indices commencent à 0 et les coordonnées valides vont de `(0,0)` à `(4,4)`.

| N° | `row` (Input) | `col` (Input) | Output (Résultat) |
|---:|---:|---:|---|
| 1 | `0` | `0` | `True` |
| 2 | `4` | `4` | `True` |
| 3 | `4` | `2` | `True` |
| 4 | `5` | `5` | `False` |
| 5 | `19` | `23` | `False` |
| 6 | `-1` | `2` | `False` |
| 7 | `2` | `-1` | `False` |
| 8 | `"1"` | `"2"` | `TypeError` ou `False` |
| 9 | `3.0` | `2` | `TypeError` ou `False` |
| 10 | `None` | `2` | `TypeError` ou `False` |

### 1.2. Validation du type de cellule (`new_type`)

| N° | `new_type` (Input) | Output (Résultat) |
|---:|---|---|
| 1 | `"gem"` | `True` |
| 2 | `"mur"` | `True` |
| 3 | `"empty"` | `True` |
| 4 | `"jocker"` | `False` |
| 5 | `"34"` | `False` |
| 6 | `""` | `False ou True car on pourrait considerer que c'est une case vide donc de type empty à discuter ...` |
| 7 | `"g" + "em"` | `False` |
| 8 | `None` | `TypeError` ou `False` |
| 9 | `34` | `TypeError` ou `False` |
| 10 | `"GEM"` | `True` (insensible à la casse) |

### 1.3. Tests de la méthode `set_element_position()`

**contexte :** la grille est initialisée, les coordonnées sont valides et la cellule ciblée est vide.

| N° | `row` | `col` | `new_type` | Output (Résultat attendu) |
|---:|---:|---:|---|---|
| 1 | `2` | `3` | `"gem"` | La cellule devient une gemme |
| 2 | `1` | `1` | `"mur"` | La cellule devient un mur |
| 3 | `0` | `0` | `"empty"` | La cellule reste inchangée |
| 4 | `4` | `4` | `"gem"` | La cellule devient une gemme |
| 5 | `5` | `2` | `"gem"` | Position invalide |
| 6 | `-1` | `2` | `"gem"` | Position invalide |
| 7 | `2` | `2` | `"jocker"` | Type invalide |
| 8 | `"1"` | `2` | `"gem"` | Type de paramètre invalide |
| 9 | `2` | `2` | `34` | Type de paramètre invalide |

**Remarque :** les résultats `False` et `TypeError` représentent des comportements possibles. Le comportement définitif dépendra des choix effectués lors de l'implémentation de la validation des paramètres.

---

# 2. Méthode `get_init_grid()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Grid`

**Code source :** [Consulter la méthode get_init_grid()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/929656ab18ae8d35f4390dc547c52a6dc84e0e1e/src/main.py#L58)

## Spécification PRE/POST

```python
def get_init_grid(self) -> Grid:
    """
    Initialise et crée les cellules de la grille.

    PRE:
        - width et height sont des entiers compris entre 5 et 10
          inclus, conformément à la règle RM-01.
        - L'objet Grid doit être correctement initialisé avec
          ses dimensions.

    POST:
        - self.grid est une grille à deux dimensions contenant
          width x height cellules de type Cell.
        - Chaque cellule est initialisée avec le type "empty".
        - Chaque cellule possède une position correspondant à
          ses coordonnées dans la grille.
        - Retourne la grille de type Grid initialisée avec des objets appartenant à la classe Cell.
    """
```

## Tests unitaires

**Auteur : Mehdi Ennaciri**

### 2.1. Validation des dimensions de la grille

| N° | `width` - colonnes (Input) | `height` - lignes (Input) | Output (Résultat attendu) |
|---:|---:|---:|---|
| 1 | `5` | `5` | Grille créée de 5 × 5 |
| 2 | `10` | `10` | Grille créée de 10 × 10 |
| 3 | `5` | `10` | Grille créée de 5 × 10 |
| 4 | `10` | `5` | Grille créée de 10 × 5 |
| 5 | `7` | `8` | Grille créée de 7 × 8 |
| 6 | `4` | `5` | `ValueError` : largeur inférieure au minimum RM-01 |
| 7 | `5` | `4` | `ValueError` : hauteur inférieure au minimum RM-01 |
| 8 | `11` | `5` | `ValueError` : largeur supérieure au maximum RM-01 |
| 9 | `5` | `11` | `ValueError` : hauteur supérieure au maximum RM-01 |
| 10 | `4` | `4` | `ValueError` : dimensions inférieures au minimum RM-01 |
| 11 | `"5"` | `5` | `TypeError` : mauvais type |
| 12 | `5` | `"5"` | `TypeError` : mauvais type |
| 13 | `5.5` | `5` | `TypeError` : nombre décimal |
| 14 | `5` | `5.5` | `TypeError` : nombre décimal |
| 15 | `None` | `5` | `TypeError` : valeur invalide |
| 16 | `19` | `20` | `ValueError` : dimensions supérieures au maximum RM-01 |

### 2.2. Vérification du contenu de la grille


| N° | Situation testée | Output (Résultat attendu) |
|---:|---|---|
| 1 | Création d'une grille | Grille créée sous forme de liste à deux dimensions |
| 2 | Création des cellules | Chaque élément est une instance de `Cell` |
| 3 | Initialisation des cellules | Chaque cellule possède le type `"empty"` |
| 4 | Vérification des positions | Chaque cellule possède les bonnes coordonnées `(row, col)` |
| 5 | Appel de `get_init_grid()` | Retourne la grille initialisée |


# 3. Méthode `display_level()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Level`

**Code source :** [Consulter la méthode display_level()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/929656ab18ae8d35f4390dc547c52a6dc84e0e1e/src/main.py#L131)

## Spécification PRE/POST

```python
def display_level(self) -> None:
    """
    Affiche le niveau en cours.

    PRE:
        - L'objet Level doit être correctement initialisé.
        - Les attributs title, instructions_count et
          max_instructions doivent être accessibles,case de départ et d'arrivée, les gemmes et les murs.
        - La grille du niveau doit être créer et initialisée(cellule).

    POST:
        - Ne retourne aucune valeur (None).
        - Affiche dans la console :
            - Le titre du niveau.
            - Le nombre d'instructions utilisées et le maximum autorisé.
            - Les instructions disponibles.
            - Le plateau de jeu avec les gemmes positionnées,
              ainsi que les cases de départ et d'arrivée.
            - Les options de lancement complet et de pas suivant.
    """
```

## Tests unitaires

**Auteur : Mehdi Ennaciri**

### 3.1. Vérification de l'affichage et des erreurs

**Contexte :** un objet `Level`.

| N° | Input | Output (Résultat attendu) |
|---:|---|---|
| 1 | Niveau correctement initialisé | Affichage du titre du niveau |
| 2 | `instructions_count = 3` et `max_instructions = 10` | Affichage de `3/10` |
| 3 | Grille contenant des gemmes | Affichage des gemmes aux bonnes positions |
| 4 | Grille contenant une case de départ | Affichage de la case de départ |
| 5 | Grille contenant une case d'arrivée | Affichage de la case d'arrivée |
| 6 | Niveau correctement initialisé | Affichage des instructions disponibles |
| 7 | Niveau correctement initialisé | Affichage de l'option lancement complet |
| 8 | Niveau correctement initialisé | Affichage de l'option pas suivant |
| 9 | Appel de `display_level()` | Retourne `None` |
| 10 | Objet `Level` non initialisé | `AttributeError` ou erreur d'initialisation |
| 11 | Attribut `title` inexistant | `AttributeError` |
| 12 | Attribut `instructions_count` inexistant | `AttributeError` |
| 13 | Attribut `max_instructions` inexistant | `AttributeError` |
| 14 | Grille non initialisée | Erreur lors de l'appel à `display_grid()` |

# Maxime Bauduin
 
---
 
## 1. Méthode `is_position_valid()`
 
**Auteur : Maxime Bauduin**
 
**Classe :** `Level`
 
[**Code source**](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/71c5cf7978cceab4cd028c6d968efadbdc2bdc4e/src/main.py#L149)
 
### Spécification PRE/POST
 
```python
def is_position_valid(self, position: Position) -> bool:
    """
    Vérifie si le robot peut se rendre sur la case indiquée par position.
 
    PRE:
        - L'objet Level est correctement initialisé et sa grille
          est créée et initialisée.
        - self.grid est une liste de lignes non vide, dont chaque ligne
          est une liste de cases (Cell) de même longueur.
        - position est un tuple (ligne, colonne) de deux entiers. Ils
          peuvent être en dehors des limites de la grille : c'est
          justement ce que la méthode vérifie.

    POST:
        - Retourne False si la position est en dehors de la grille
          (RM-01, EF-04.2) : une position est dans la grille uniquement
          si 0 <= row < height et 0 <= column < width.
        - Retourne False si la cellule contient un mur, de type "wall"
          (RM-06, EF-04.1).
        - Retourne True dans tous les autres cas.
        - La grille et le niveau ne sont pas modifiés.
        - Lève une TypeError si position n'est pas un tuple de deux
          éléments ou si la ligne / la colonne ne sont pas des entiers.
    """
```
 
### Tests unitaires
 
**Auteur : Maxime Bauduin**
 
**Contexte :** le niveau de démonstration du MVP, sur une grille de 5 × 5 (coordonnées valides de `(0,0)` à `(4,4)`). Le robot est en `(4,0)`, l'arrivée en `(0,4)` et les gemmes en `(1,3)` et `(2,0)`. On ajoute un mur en `(2,2)`. Les positions se lisent d'abord ligne et ensuite colonne : `Position(ligne, colonne)`.
 
| N° | `position` (Input) | Output (Résultat attendu) |
|---:|---|---|
| 1 | `Position(3, 0)` | `True` (case vide) |
| 2 | `Position(1, 3)` | `True` (une gemme n'est pas un obstacle) |
| 3 | `Position(0, 4)` | `True` (case d'arrivée) |
| 4 | `Position(4, 0)` | `True` (case de départ du robot) |
| 5 | `Position(2, 2)` | `False` (mur) |
| 6 | `Position(-1, 0)` | `False` (hors grille, en haut) |
| 7 | `Position(0, -1)` | `False` (hors grille, à gauche) |
| 8 | `Position(5, 0)` | `False` (hors grille, en bas) |
| 9 | `Position(0, 5)` | `False` (hors grille, à droite) |
| 10 | `Position(12, 30)` | `False` (hors grille) |
| 11 | `Position("1", 2)` | `TypeError` : mauvais type |
| 12 | `Position(2.0, 1)` | `TypeError` : nombre décimal |
| 13 | `(2, 1)` (tuple au lieu de `Position`) | `TypeError` : mauvais type |
| 14 | `None` | `TypeError` : valeur invalide |
 
**Remarque :** les tests n°6 et n°7 sont importants, car en Python `grid[-1]` renvoie la dernière ligne au lieu de lever une erreur. Les limites doivent donc être vérifiées **avant** d'accéder à la cellule.
 
---
 
## 2. Méthode `report_failure()`
 
**Auteur : Maxime Bauduin**
 
**Classe :** `Program`
 
[**Code source**](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/71c5cf7978cceab4cd028c6d968efadbdc2bdc4e/src/main.py#L92)
 
### Spécification PRE/POST
 
```python
def report_failure(self, position: Position, level: Level) -> str:
    """
    Enregistre l'échec de l'essai en cours et construit le message
    explicatif neutre à afficher à l'élève.
    Appelée par run_all() ou run_step_by_step() lorsque le robot
    tente d'aller sur une case refusée par level.is_position_valid().
 
    PRE:
        - L'objet Program est correctement initialisé.
        - Une exécution est en cours : current_step est l'indice de
          l'instruction en cours, compris entre 0 et len(instructions) - 1.
        - level est un objet Level correctement initialisé.
        - position est un tuple (ligne, colonne) correspondant à la case
          que le robot a tenté d'atteindre,, et level.is_position_valid(position)
          vaut False.

    POST:
        - failed_step prend la valeur current_step + 1 : l'étape est
          numérotée à partir de 1 pour l'élève (EF-04.4).
        - error_message contient le message de l'erreur (EF-04.3) :
            - position hors grille ->
              "Le robot a essayé de sortir de la grille à l'étape {failed_step}."
            - position sur un mur ->
              "Le robot s'est cogné dans un mur à l'étape {failed_step}."
        - Retourne error_message.
        - La liste instructions et la position du robot ne sont pas
          modifiées : l'élève peut corriger son programme et le relancer
          (EF-04.5, EF-04.6).
        - Le message est neutre et ne contient aucun terme culpabilisant
          comme « Perdu » ou « Game over » (ENF-03, ENF-09).
        - Lève une TypeError si position n'est pas un tuple de deux
          éléments ou si level n'est pas un objet Level, une ValueError si position est
          valide (aucune erreur à signaler).
    """
```
 
### Tests unitaires
 
**Auteur : Maxime Bauduin**
 
#### 2.1. Vérification des messages retournés
 
**Contexte :** le même niveau qu'au point 1 (grille 5 × 5, mur en `(2,2)`). Le programme contient 6 instructions et une exécution est en cours.
 
| N° | `current_step` | `position` (Input) | Output (Résultat attendu) |
|---:|---:|---|---|
| 1 | `3` | `Position(2, 2)` | `"Le robot s'est cogné dans un mur à l'étape 4."` |
| 2 | `0` | `Position(2, 2)` | `"Le robot s'est cogné dans un mur à l'étape 1."` |
| 3 | `4` | `Position(-1, 0)` | `"Le robot a essayé de sortir de la grille à l'étape 5."` |
| 4 | `5` | `Position(4, 5)` | `"Le robot a essayé de sortir de la grille à l'étape 6."` |
| 5 | `2` | `Position(3, 0)` | `ValueError` : la case est valide, aucune erreur à signaler |
| 6 | `2` | `Position(1, 3)` | `ValueError` : une gemme n'est pas une erreur |
| 7 | `2` | `(2, 2)` (tuple) | `TypeError` : mauvais type |
| 8 | `2` | `None` | `TypeError` : valeur invalide |
 
#### 2.2. Vérification de l'état après un échec
 
**Contexte :** même programme qu'au point 2.1, appel de `report_failure(Position(2, 2), level)` avec `current_step = 4`.
 
| N° | Situation testée | Output (Résultat attendu) |
|---:|---|---|
| 1 | Étape de l'erreur | `failed_step == 4` |
| 2 | Message enregistré | `error_message == "Le robot s'est cogné dans un mur à l'étape 4."` |
| 3 | Programme de l'élève | `instructions` contient toujours les 6 mêmes instructions, dans le même ordre |
| 4 | Position du robot | Le robot reste sur la case qu'il occupait avant l'instruction fautive |
| 5 | Contenu du message | Le message ne contient ni « Perdu » ni « Game over » |
| 6 | Deuxième échec après correction (`current_step = 2`, sortie de grille) | `failed_step == 2` et `error_message` est remplacé par le nouveau message |
 
---
 
## 3. Méthode `calculate_stars()`
 
**Auteur : Maxime Bauduin**
 
**Classe :** `LevelResult`
 
[**Code source**](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/71c5cf7978cceab4cd028c6d968efadbdc2bdc4e/src/main.py#L44)
 
### Spécification PRE/POST
 
```python
def calculate_stars(self, level: Level) -> int:
    """
    Calcule et enregistre le nombre d'étoiles obtenues par l'élève
    à la réussite d'un niveau, selon la règle RM-02.
 
    PRE:
        - L'objet LevelResult doit être correctement initialisé.
        - Le niveau a été réussi : completed vaut True (RM-08).
        - level est un objet Level correctement initialisé, avec
          reference_solution_instructions entier >= 1 et
          max_instructions entier >= reference_solution_instructions.
        - instructions_count est un entier compris entre 1 et
          level.max_instructions inclus.
 
    POST:
        - Retourne 3 si instructions_count <= reference_solution_instructions
          (aussi court que la formatrice, ou plus court).
        - Retourne 2 si reference_solution_instructions < instructions_count
          <= reference_solution_instructions + 2.
        - Retourne 1 si instructions_count > reference_solution_instructions + 2.
        - stars_count prend la valeur retournée.
        - La valeur est toujours 1, 2 ou 3 : on ne peut jamais obtenir
          0 étoile sur un niveau réussi (ENF-03).
        - L'objet level n'est pas modifié.
        - Lève une ValueError si completed vaut False ou si
          instructions_count est hors bornes, une TypeError si level
          n'est pas un objet Level ou si instructions_count n'est pas
          un entier.
    """
```
 
### Tests unitaires
 
**Auteur : Maxime Bauduin**
 
**Contexte :** un objet `Level` avec `reference_solution_instructions = 5` et `max_instructions = 10`, et un objet `LevelResult` avec `completed = True`.
 
| N° | `instructions_count` | Output (Résultat attendu) |
|---:|---:|---|
| 1 | `5` | `3` (aussi court que la formatrice) |
| 2 | `4` | `3` (plus court que la formatrice) |
| 3 | `1` | `3` (borne minimale) |
| 4 | `6` | `2` (1 instruction de plus) |
| 5 | `7` | `2` (2 instructions de plus, limite) |
| 6 | `8` | `1` (3 instructions de plus) |
| 7 | `10` | `1` (borne maximale) |
| 8 | `0` | `ValueError` : programme vide |
| 9 | `-2` | `ValueError` : valeur négative |
| 10 | `11` | `ValueError` : dépasse `max_instructions` |
| 11 | `"5"` | `TypeError` : mauvais type |
| 12 | `5.0` | `TypeError` : nombre décimal |
 
| N° | Autre situation testée | Output (Résultat attendu) |
|---:|---|---|
| 13 | `completed = False`, `instructions_count = 5` | `ValueError` : niveau non réussi |
| 14 | `level = None` | `TypeError` : valeur invalide |
| 15 | Appel avec `instructions_count = 6` | `stars_count == 2` après l'appel |
 
**Remarque :** les tests n°5 et n°6 vérifient précisément la limite entre 2 et 1 étoile définie par RM-02 (« jusqu'à 2 instructions de plus »).


# 1. Méthode `add_instruction()`

**Auteur : Robin Chaumont**

**Classe :** `Program`

## Spécification PRE/POST

```python
def add_instruction(self, instruction_name: str, level_name: level)
    """
    Ajoute une instruction a la fin du programme

    PRE:
        - instruction_name doit être une instruction autorisée pour ce niveau
        - level_name désigne le niveau auquel le programme correspond
    POST:
        - l'instruction est ajoutée à une liste nomée level_name si l'instruction est bien dans la liste des instructions autorisées
    """
```

## tests unitaires

### 1.1. validation instruction_name

**Auteur : Robin Chaumont**

**Contexte :** les seules instructions autorisées sont avancer, tourner à droite/gauche et ramasser une gemme.

|N°|instruction_name (Input)|Output|
|---|---|---|
|1|"avancer"|True|
|2|"tourner à gauche"|True|
|3|"tourcner à droite"|True|
|4|"ramasser une gemme"|True|
|5|"reculer"|ValueError|
|6|""|ValueError|
|7|1|TypeError ou False|
|8|5.7|TypeError ou False|
|9|None|TypeError ou False|


### 1.2 validation level_name

|N°|level_name (Input)|Output|
|---|---|---|
|1|(le nom d'un niveau enregistré)|True|
|2|(n'importe quelle autre string)|False|
|3|4|TypeError ou False|
|4|7.9| TypeError ou False|
|5|None|TypeError ou False|


# 2. Méthode remove_instruction()

**Auteur : Robin Chaumont**

**Classe :** `Program`

## Spécification PRE/POST

```python
def remove_instruction(instruction_number: int, level_name: level)
    """
    PRE:
        -instruction_number est un entier compris entre 1 et la longueur de la liste d'instruction du niveau
        - level_name désigne le niveau auquel le programme correspond
    POST:
        -l'instruction désignée par son numéro de ligne est retiré de la liste si son numéro corespond bien à une valeur dans la liste d'instruction du programme
    """
```

## tests unitaires

### 2.1 validation instruction_number

**Auteur : Robin Chaumont**

**Contexte :** les valeurs doivent être inférieure au nombre d'instruction dans la liste

|N°|instruction_number(Input)|Output|
|---|---|---|
|1|(une valeur disponible dans la liste)|True|
|2|(une valeur non disponible dans la liste)|False|
|3|"1"|TypeError ou False|
|4|2.8|TypeError ou False|
|5|None|TypeError ou False|


### 2.2 validation level_name

|N°|level_name (Input)|Output|
|---|---|---|
|1|(le nom d'un niveau enregistré)|True|
|2|(n'importe quelle autre string)|False|
|3|4|TypeError ou False|
|4|7.9| TypeError ou False|
|5|None|TypeError ou False|


# 3. Méthode count_instruction()

**Auteur : Robin Chaumont**

**Classe :** `Program`

## Spécification PRE/POST

```python
def count_instruction(level_name: level)
    """
    PRE:
        - la liste d'instruction doit exister pour le niveau sélectioné
        - level_name désigne le niveau auquel la liste appartien
    POST:
        - retourne le nombre d'instructions dans la liste du niveau
    """
```

## tests unitaires

### 3.1 validation level_name

|N°|level_name (Input)|Output|
|---|---|---|
|1|(le nom d'un niveau enregistré)|True|
|2|(n'importe quelle autre string)|False|
|3|4|TypeError ou False|
|4|7.9| TypeError ou False|
|5|None|TypeError ou False|


***

# 1. Méthode `run_all()`

**Auteur : Hongkun Yu**

**Classe :** `Program`

**Code source :** [run_all()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/5bb14f0dd010347382c4c5ed25aee55205220f1b/src/main.py#L12)

## Spécification PRE/POST

```python
def run_all(self) -> bool:
    """
    Exécute toutes les instructions du programme dans l'ordre jusqu'à la fin ou jusqu'à une erreur.

    PRE:
        - Le programme a au moins un instruction (self.instructions non vide).
        - Le robot associé et le niveau (grid, murs, gemmes, arrivée) sont correctement initialisés.
    POST:
        - Exécute séquentiellement l'intégralité des instructions du programme (RM-03).
        - Met à jour l'état du robot (position, direction) et l'état d'exécution (current_step, failed_step, error_message).
        - S'arrête si le robot tape un mur (RM-06) ou sort de la grille (RM-01).
        - Retourne True si tout réussit, False si une erreur survient.
    """
```

## tests unitaires

### 1.1. validation de l'exécution globale

**Auteur : Hongkun Yu**

**Contexte :** exécution complète d'une liste d'instructions valides ou comportant des obstacles.

|N°|État du Programme et du Niveau (Input)|Output attendu|
|---|---|---|
|1|Liste d'instructions valides menant au succès|`True`|
|2|Liste contenant un mouvement vers un mur (`RM-06`)|`False`|
|3|Liste entraînant une sortie de grille (`RM-01`)|`False`|
|4|Liste d'instructions vide|`False`|
|5|Robot ou niveau non initialisé (`None`)|`TypeError`|

# 2. Méthode `run_step_by_step()`

**Auteur : Hongkun Yu**

**Classe :** `Program`

**Code source :** [run_step_by_step()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/5bb14f0dd010347382c4c5ed25aee55205220f1b/src/main.py#L16)

## Spécification PRE/POST

```python
def run_step_by_step(self) -> bool:
    """
    Exécute une seule instruction du programme à l'étape actuelle (current_step).

    PRE:
        - current_step doit être un entier valide compris entre 0 et len(self.instructions) - 1.
        - Le robot et le niveau sont initialisés.
    POST:
        - Exécute l'instruction pointée par self.current_step (RM-03).
        - Incrémente self.current_step de 1 si l'exécution de l'instruction réussit.
        - Met à jour failed_step et error_message si une collision (RM-06) ou une sortie de grille se produit.
        - Retourne True si l'étape passe, False en cas de blocage ou en cas d'échec.
    """
```

## tests unitaires

### 2.1. validation de l'exécution pas à pas

**Auteur : Hongkun Yu**

**Contexte :** exécution instruction par instruction via le commande ou le bouton « Pas suivant ».

|N°|État de `current_step` et Programme(Input)|Output attendu|
|---|---|---|
|1|`current_step` pointe vers une instruction valide non encore exécutée|`True`|
|2|`current_step` pointe vers une instruction qui provoque un échec|`False`|
|3|`current_step` dépasse la longueur de la liste d'instructions `(current_step >= len)`|`False`|
|4|`current_step` de type non entier (ex: "0", 6.7 et None)|`TypeError`|

# 3. Méthode `reached()`

**Auteur : Hongkun Yu**

**Classe :** `Program`

**Code source :** [reached()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/5bb14f0dd010347382c4c5ed25aee55205220f1b/src/main.py#L20)

## Spécification PRE/POST

```python
def reached(self) -> bool:
    """
    Vérifie si le robot a atteint la position d'arrivée (arrival_position) du niveau.

    PRE:
        - Le niveau possède une case d'arrivée définie (arrival_position / RM-08).
        - La position actuelle du robot (robot.current_position) doit être initialisée.
    POST:
        - Compare la position actuelle du robot avec la case d'arrivée du niveau (D-01.3).
        - Retourne True si les coordonnées correspondent exactement, False dans le cas contraire.
    """
```

## tests unitaires

### 3.1. validation de la condition d'arrivée

**Auteur : Hongkun Yu**

**Contexte :** vérification de la position du robot par rapport à l'arrivée (`arrival_position`).

|N°|Position du Robot vs Arrivée (Input)|Output attendu|
|---|---|---|
|1|`robot.current_position == level.arrival_position`|`True`|
|2|`robot.current_position != level.arrival_position`|`False`|
|3|Position du robot non définie|`TypeError`|
|4|Niveau sans `arrival_position` configurée|`ValueError`|

