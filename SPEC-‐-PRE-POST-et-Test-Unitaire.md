# Spécifications et tests unitaires

Cette page présente les différentes spécifications **PRE/POST** des méthodes sélectionnées, ainsi que les tests unitaires associés. Elle permet de définir les conditions d'utilisation de chaque méthode et de vérifier leur bon fonctionnement, y compris dans les cas d'erreur.

---

##  Spécifications et tests unitaires – Classe `Grid`

Cette page présente les différentes spécifications **PRE/POST** des méthodes  pour la classe `Grid` ainsi que les jeux de données (inputs/outputs) et les tests unitaires associés. Il y a **4 réalisation de spec pre/post.**

---

# 1. Constructeur `__init__()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Grid`

**Fichier de la classe:** `src/model/Grid.py`
**lien vers la classe  :** [cliquer ici pour afficher la classe ](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d16db9b8f8e0396747505e4bc6e3d65bdfb11a46/src/model/Grid.py#L5)

## Spécification PRE/POST

```python
def __init__(self, height: int = 5, width: int = 5) -> None:
    """
    Initialise une nouvelle grille.

    PRE :
        - height doit être un entier.
        - width doit être un entier.
        - height doit être compris entre 5 et 10.
        - width doit être compris entre 5 et 10.

    POST :
        - L'attribut __height contient la hauteur demandée.
        - L'attribut __width contient la largeur demandée.
        - L'attribut __grid est initialisé avec une liste vide.
        - Lève TypeError si height ou width n'est pas un entier.
        - Lève HeightGridDimensionsError si height est inférieur à 5 ou supérieur à 10.
        - Lève WidthGridDimensionsError si width est inférieur à 5 ou supérieur à 10.
    """
```

## Tests unitaires

### 1.1. Validation des dimensions, types et bornes (`height` et `width`)

**Auteur : Mehdi Ennaciri**

**Contexte :** création d'une instance `Grid(height, width)`. Les dimensions autorisées sont des entiers de `5` (borne min) à `10` (borne max) voir **RM-01**.

| N° | `height` (Input) | `width` (Input) | Description (Cas testé) | Output (Résultat attendu) |
|---:|---:|---:|---|---|
| 1 | *(défaut = 5)* | *(défaut = 5)* | Borne minimale valide | `height = 5`, `width = 5`, `grid = []` |
| 2 | `10` | `10` | Borne maximale valide | `height = 10`, `width = 10`, `grid = []` |
| 3 | `8` | `7` | Valeurs intermédiaires | `height = 8`, `width = 7`, `grid = []` |
| 4 | `"5"` | `5` | Type invalide (`str`) | Lève `TypeError` |
| 5 | `5` | `5.5` | Type invalide (`float`) | Lève `TypeError` |
| 6 | `4` | `5` | Juste sous la borne min | Lève `HeightGridDimensionsError` |
| 7 | `11` | `5` | Juste au-dessus de la borne max | Lève `HeightGridDimensionsError` |
| 8 | `5` | `4` | Juste sous la borne min | Lève `WidthGridDimensionsError` |
| 9 | `5` | `11` | Juste au-dessus de la borne max | Lève `WidthGridDimensionsError` |
| 10 | `4` | `11` | Deux dimensions invalides | Lève `HeightGridDimensionsError` |

---
[code du test unitaire pour le constructeur __init__() commencant de la ligne 8 à 53](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/541bc6ff33bda7471c8e6c83a00477bd54d2b067/tests/test_Grid.py#L8)

***nb: la fonction [setUp() ](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d16db9b8f8e0396747505e4bc6e3d65bdfb11a46/tests/test_Grid.py#L8) permet  de préparer et réinitialise automatiquement les données de base avant chaque test pour éviter les répétitions et garder que chaque test soit indépendant.***

# 2. Méthode `reset_grid()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Grid`

**Fichier de la classe :** `src/model/Grid.py`
**lien vers la classe  :** [cliquer ici pour afficher la classe ](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d16db9b8f8e0396747505e4bc6e3d65bdfb11a46/src/model/Grid.py#L5)

## Spécification PRE/POST

```python
def reset_grid(self) -> None:
    """
    Initialise la grille avec des cellules vides.

    PRE :
        - L'objet Grid doit être correctement initialisé.
        - Les dimensions de la grille doivent être valides.

    POST :
        - La grille contient exactement height lignes.
        - Chaque ligne contient exactement width cellules.
        - Toutes les cellules sont de type "empty".
        - Chaque cellule est un objet distinct.
        - La grille est réinitialisée si elle était déjà initialisée.
        - Retourne None.
        - Aucune exception n'est levée.
    """
```

## Tests unitaires

### 2.1. Vérification du contenu et de la réinitialisation

**Auteur : Mehdi Ennaciri**

**Contexte :** grille `Grid(5, 5)` sur laquelle on appelle `init_grid()`.

| N° | Description (Input) | Output (Résultat attendu) |
|---:|---|---|
| 1 | Appel de `init_grid()` sur une grille `5 × 5` | `len(grid) == 5` et `len(row) == 5` pour chaque ligne |
| 2 | Lecture de `cell.type_cell` sur toute la grille | Toutes les cellules ont le type `"empty"` |
| 3 | Modification de `grid[0][0].type_cell = "gem"` | `grid[0][1].type_cell` reste `"empty"` (objets distincts en mémoire) |
| 4 | Récupération de la valeur de retour de `init_grid()` | Retourne `None` |
| 5 | Second appel à `init_grid()` sur la même grille | La grille conserve ses dimensions `5 × 5` |

---

[code du test unitaire pour la méthode init_grid() commencant de la ligne 55 à 73](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/541bc6ff33bda7471c8e6c83a00477bd54d2b067/tests/test_Grid.py#L55)


# 3. Méthode `put_element_at_element_position()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Grid`

**Fichier de la classe :** `src/model/Grid.py`
**lien vers la classe  :** [cliquer ici pour afficher la classe ](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d16db9b8f8e0396747505e4bc6e3d65bdfb11a46/src/model/Grid.py#L5)
## Spécification PRE/POST

```python
def put_element_at_element_position(self, row: int, col: int, type_cell: str | None) -> None:
    """
    Place un élément dans la grille.

    PRE :
        - La grille doit être initialisée.
        - row et col doivent être des entiers.
        - 0 <= row < height.
        - 0 <= col < width.
        - type_cell doit appartenir à TYPE_FOR_CELL.
        - La cellule sélectionnée doit être vide.

    POST :
        - La cellule située à la position (row, col) contient type_cell.
        - Les autres cellules restent inchangées.
        - Lève TypeError si row ou col n'est pas un entier.
        - Lève NegativeValueError si row ou col est négatif.
        - Lève RowPositionError si la ligne est hors de la grille.
        - Lève ColPositionError si la colonne est hors de la grille.
        - Lève NotAllowedPosition si la cellule est déjà occupée.
        - Lève NotAllowedDomainError si type_cell est invalide.
    """
```

## Tests unitaires

### 3.1. Validation des coordonnées aux limites et du placement

**Auteur : Mehdi Ennaciri**

**Contexte :** grille de `5 × 5` initialisée. Les indices valides vont de `(0, 0)` (borne min) à `(4, 4)` (borne max).

| N° | `row` (Input) | `col` (Input) | `type_cell` (Input) | Description (cas testé) | Output (Résultat attendu) |
|---:|---:|---:|---|---|---|
| 1 | `0` | `0` | `"robot"` | `"empty"` (Borne min valide) | `grid[0][0].type_cell == "robot"` |
| 2 | `2` | `3` | `"gem"` | `"empty"` (Position normale) | `grid[2][3].type_cell == "gem"` |
| 3 | `4` | `4` | `"wall"` | `"empty"` (Borne max valide) | `grid[4][4].type_cell == "wall"` |
| 4 | `1` | `2` | *(non modifié)* | `"empty"` (Intégrité) | `grid[1][2].type_cell` reste `"empty"` |
| 5 | `-1` | `2` | `"gem"` | Juste sous la borne min | Lève `NegativeValueError` |
| 6 | `2` | `-1` | `"gem"` | Juste sous la borne min | Lève `NegativeValueError` |
| 7 | `5` | `2` | `"gem"` | Juste au-dessus de la borne max | Lève `RowPositionError` |
| 8 | `2` | `5` | `"gem"` | Juste au-dessus de la borne max | Lève `ColPositionError` |
| 9 | `1.5` | `2` | `"gem"` | Type invalide (`float`) | Lève `TypeError` |
| 10 | `1` | `1` | `"wall"` | `"gem"` (Case déjà occupée) | Lève `NotAllowedPosition` |
| 11 | `2` | `2` | `"banana"` | `"empty"` (Type invalide) | Lève `NotAllowedDomainError` |

---
[code du test unitaire pour la méthode set_element_grid() commencant de la ligne 77 à 112](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/541bc6ff33bda7471c8e6c83a00477bd54d2b067/tests/test_Grid.py#L77)


# 4. Méthode `get_count_cell_available()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Grid`

**Fichier de la classe :** `src/model/Grid.py`
**lien vers la classe  :** [cliquer ici pour afficher la classe ](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d16db9b8f8e0396747505e4bc6e3d65bdfb11a46/src/model/Grid.py#L5)

## Spécification PRE/POST

```python
def get_count_cell_available(self, cell_type: str) -> int:
    """
    Compte le nombre de cellules correspondant à un type donné.

    PRE :
        - La grille doit être initialisée.
        - cell_type doit être une chaîne de caractères.

    POST :
        - Retourne le nombre de cellules dont le type correspond à cell_type.
        - Retourne 0 si aucune cellule ne correspond au type demandé.
        - La grille reste inchangée.
        - La valeur retournée est un entier positif ou nul.
        - Aucune exception n'est levée.
    """
```

## Tests unitaires

### 4.1. Vérification du comptage par type de cellule

**Auteur : Mehdi Ennaciri**

**Contexte :** grille de `5 × 5` (25 cellules au total).

| N° | Description | `cell_type` (Input) | Output (Résultat attendu) |
|---:|---|---|---:|
| 1 | Grille vide (`5 × 5`) | `"empty"` | `25` |
| 2 | Grille vide (`5 × 5`) | `"banana"` | `0` |
| 3 | Grille avec 2 `"gem"`, 1 `"wall"`, 1 `"robot"`, 1 `"arrival"` | `"gem"` | `2` |
| 4 | Grille avec 2 `"gem"`, 1 `"wall"`, 1 `"robot"`, 1 `"arrival"` | `"wall"` | `1` |
| 5 | Grille avec 2 `"gem"`, 1 `"wall"`, 1 `"robot"`, 1 `"arrival"` | `"robot"` | `1` |
| 6 | Grille avec 2 `"gem"`, 1 `"wall"`, 1 `"robot"`, 1 `"arrival"` | `"arrival"` | `1` |
| 7 | Grille avec 2 `"gem"`, 1 `"wall"`, 1 `"robot"`, 1 `"arrival"` | `"empty"` | `20` |

---
[code du test unitaire pour la méthode get_count_cell_available() commencant de la ligne 116 à 132](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/541bc6ff33bda7471c8e6c83a00477bd54d2b067/tests/test_Grid.py#L116)

# 5. Exécution des tests

Les tests unitaires sont implémentés dans le fichier `tests/test_Grid.py`. Pour les exécuter depuis la racine du projet donc dans **~/Dev2Projet-2026-2027** : 

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

| Version | Auteur | Date | Modification | Usage IA |
| ------ | ------ | ------ | ------ | ------ |
| v0.1 | Maxime | 25/11/2026 | Version initiale : `is_position_valid()`, `report_failure()`, `calculate_stars()` | Aide à la rédaction : Claude (Anthropic) Opus 5.5 |
| v1.0 | Maxime | 20/12/2026 | Mise à jour avec le code final : `calculate_stars()`, `is_better_than()` et `from_dict()` (classe `LevelResult`) ; tests unitaires écrits dans `tests/test_LevelResult.py` | Aide à la rédaction et aux tests : Claude (Anthropic) Opus 5.5 |

---

## 1. Méthode `calculate_stars()`

**Auteur : Maxime Bauduin**

**Classe :** `LevelResult`

**Fichier de la classe :** `src/model/LevelResult.py`

**Lien vers la méthode :** [calculate_stars()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d7714dd70686a2ba562d235aa36a840de0a62f23/src/model/LevelResult.py#L37)

### Spécification PRE/POST

```python
def calculate_stars(self, level: Level) -> int:
    """
    Calcule et enregistre le nombre d'étoiles obtenues par l'élève
    à la réussite d'un niveau, selon la règle RM-02.

    PRE:
        - Le niveau a été réussi : completed vaut True (RM-08).
        - level est un objet Level avec reference_solution_instructions_count
          entier >= 1 et max_instructions >= reference_solution_instructions_count.
        - instructions_count est un entier compris entre 1 et
          level.max_instructions inclus.

    POST:
        - Retourne 3 si instructions_count <= reference_solution_instructions_count.
        - Retourne 2 si reference_solution_instructions_count < instructions_count
          <= reference_solution_instructions_count + 2.
        - Retourne 1 si instructions_count > reference_solution_instructions_count + 2.
        - stars_count prend la valeur retournée.
        - L'objet level n'est pas modifié.
        - Lève une TypeError si level n'est pas un objet Level ou si
          instructions_count n'est pas un entier, une ValueError si
          completed vaut False ou si instructions_count est hors bornes.
    """
```

### Tests unitaires

**Auteur : Maxime Bauduin**

**Contexte :** un objet `Level` avec `reference_solution_instructions_count = 5` et `max_instructions = 10`, et un objet `LevelResult` avec `completed = True`. La solution de référence est celle trouvée par la formatrice lors du test du niveau (F-06).

| N° | `instructions_count` (Input) | Description (Cas testé) | Output (Résultat attendu) |
|---:|---:|---|---|
| 1 | `5` | Aussi court que la formatrice | `3` |
| 2 | `4` | Plus court que la formatrice | `3` |
| 3 | `1` | Borne minimale | `3` |
| 4 | `6` | 1 instruction de plus | `2` |
| 5 | `7` | 2 instructions de plus (limite 2 / 1 étoile) | `2` |
| 6 | `8` | 3 instructions de plus (limite 2 / 1 étoile) | `1` |
| 7 | `10` | Borne maximale | `1` |
| 8 | `0` | Programme vide | Lève `ValueError` |
| 9 | `-2` | Valeur négative | Lève `ValueError` |
| 10 | `11` | Dépasse `max_instructions` | Lève `ValueError` |
| 11 | `"5"` | Mauvais type (`str`) | Lève `TypeError` |
| 12 | `5.0` | Mauvais type (`float`) | Lève `TypeError` |

| N° | Autre situation testée | Output (Résultat attendu) |
|---:|---|---|
| 13 | `completed = False`, `instructions_count = 5` | Lève `ValueError` (niveau non réussi) |
| 14 | `level = None` | Lève `TypeError` |
| 15 | Appel avec `instructions_count = 6` | `stars_count == 2` après l'appel, `level` inchangé |

---

## 2. Méthode `is_better_than()`

**Auteur : Maxime Bauduin**

**Classe :** `LevelResult`

**Fichier de la classe :** `src/model/LevelResult.py`

**Lien vers la méthode :** [is_better_than()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d7714dd70686a2ba562d235aa36a840de0a62f23/src/model/LevelResult.py#L83)

**Rôle dans F-04 :** quand un élève réussit un niveau qu'il avait déjà réussi, `save_result()` (module `result_storage`) appelle cette méthode pour savoir s'il faut remplacer l'ancien résultat. Ainsi, la progression enregistrée (D-02) garde toujours le meilleur essai, et un essai moins bon ne fait jamais perdre d'étoiles à l'élève (ENF-03).

### Spécification PRE/POST

```python
def is_better_than(self, other: "LevelResult") -> bool:
    """
    Indique si ce résultat est meilleur qu'un autre résultat du même
    niveau, pour ne garder que le meilleur essai du joueur (D-02).

    PRE:
        - other est un objet LevelResult du même niveau (même title).
        - stars_count et instructions_count des deux résultats sont des
          entiers déjà calculés (calculate_stars() a été appelée).

    POST:
        - Si les deux résultats n'ont pas le même nombre d'étoiles :
          retourne True si self a plus d'étoiles que other, False sinon (RM-02).
        - Si les deux résultats ont le même nombre d'étoiles :
          retourne True si self a utilisé strictement moins d'instructions
          que other, False sinon.
        - Retourne False si les deux résultats sont identiques
          (l'ancien résultat est conservé).
        - self et other ne sont pas modifiés.
        - Lève une AttributeError si other n'est pas un objet LevelResult
          (ex. None).
    """
```

### Tests unitaires

**Auteur : Maxime Bauduin**

**Contexte :** deux objets `LevelResult` du même niveau, avec `completed = True`. On note un résultat `(étoiles, instructions)`.

| N° | `self` (Input) | `other` (Input) | Description (Cas testé) | Output (Résultat attendu) |
|---:|---|---|---|---|
| 1 | `(3, 6)` | `(2, 4)` | Plus d'étoiles, même avec plus d'instructions | `True` |
| 2 | `(1, 3)` | `(2, 9)` | Moins d'étoiles, même avec moins d'instructions | `False` |
| 3 | `(3, 4)` | `(3, 5)` | Mêmes étoiles, moins d'instructions | `True` |
| 4 | `(2, 6)` | `(2, 6)` | Résultat identique | `False` |
| 5 | `(2, 7)` | `(2, 6)` | Mêmes étoiles, plus d'instructions | `False` |
| 6 | `(3, 4)` | `(2, 6)` | Les objets après l'appel | `self` et `other` inchangés |
| 7 | `(3, 4)` | `None` | PRE non respectée | Lève `AttributeError` |

---

## 3. Méthode `from_dict()`

**Auteur : Maxime Bauduin**

**Classe :** `LevelResult` (méthode statique)

**Fichier de la classe :** `src/model/LevelResult.py`

**Lien vers la méthode :** [from_dict()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d7714dd70686a2ba562d235aa36a840de0a62f23/src/model/LevelResult.py#L97)

**Rôle dans F-04 :** les résultats des joueurs sont enregistrés dans `data/player_record.json` sous forme de dictionnaires (`to_dict()`). Pour comparer un nouvel essai avec l'ancien, `save_result()` et `load_result()` recréent l'ancien résultat avec `from_dict()`, puis appellent `is_better_than()`.

### Spécification PRE/POST

```python
@staticmethod
def from_dict(data: dict) -> "LevelResult":
    """
    Recrée un objet LevelResult à partir d'un dictionnaire lu dans
    data/player_record.json (D-02).

    PRE:
        - data est un dictionnaire qui contient les clés "title" (str),
          "completed" (bool), "instructions_count" (int) et
          "stars_count" (int), comme celui produit par to_dict().

    POST:
        - Retourne un nouvel objet LevelResult dont title, completed,
          instructions_count et stars_count ont les valeurs de data.
        - from_dict(result.to_dict()) donne un résultat identique à result.
        - Les clés en plus dans data sont ignorées.
        - data n'est pas modifié.
        - Lève une KeyError si une des quatre clés manque, une TypeError
          si data vaut None.
    """
```

### Tests unitaires

**Auteur : Maxime Bauduin**

**Contexte :** dictionnaire `{"title": "Niveau test", "completed": True, "instructions_count": 6, "stars_count": 2}`, comme ceux enregistrés dans `player_record.json`.

| N° | `data` (Input) | Description (Cas testé) | Output (Résultat attendu) |
|---:|---|---|---|
| 1 | Dictionnaire complet | Lecture normale | Objet `LevelResult` avec `title = "Niveau test"`, `completed = True`, `instructions_count = 6`, `stars_count = 2` |
| 2 | `LevelResult("Niveau 2", True, 4, 3).to_dict()` | Aller-retour `to_dict()` → `from_dict()` | Résultat identique à l'original |
| 3 | Dictionnaire complet | Le dictionnaire après l'appel | `data` inchangé |
| 4 | Dictionnaire complet + clé `"date"` | Clé en plus | Clé ignorée, `stars_count = 2` |
| 5 | Dictionnaire sans `"stars_count"` | Clé manquante | Lève `KeyError` |
| 6 | `None` | PRE non respectée | Lève `TypeError` |

---

## 4. Exécution des tests

Les tests unitaires sont implémentés dans le fichier `tests/test_LevelResult.py`. Pour les exécuter depuis la racine du projet donc dans **~/Dev2Projet-2026-2027** :

```bash
PYTHONPATH=src python3 -m unittest tests.test_LevelResult -v
```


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

# Spécifications et tests unitaires – Classe `Program` (partie exécution)

***nb :*** *les collisions avec un mur (RM-06), sorties de grille (RM-01) ou listes d'instructions vides (CA-03.4) font partie des essais normaux de l'élève (EF-04) : ils sont donc signalés par un retour `False` accompagné d'un message d'erreur et de l'étape d'échec, sans interrompre l'application. Les vraies erreurs de type ou d'initialisation (`None`, mauvais type) lèvent quant à elles une exception `TypeError`.*

# 1. Méthode `do_action()`

**Auteur : Hongkun Yu**

**Classe :** `Program`

**Fichier de la classe :** `src/model/Program.py`  
**Lien vers la classe :** [do_action()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/934a2dacd6eb1c4c2bfbcee440296808c6459d41/src/model/Program.py#L116)

## Spécification PRE/POST

```python
def do_action(self, action: str) -> bool:
    """
    Exécute une action de base du robot sur la grille.

    PRE :
        - Le robot et le niveau sont initialisés.

    POST :
        - Si action vaut "forward" (EF-03.3, RM-04) : fait avancer le robot d'une case et retourne True.
        - Si le déplacement sort de la grille (RM-01, EF-04.2) ou heurte un mur (RM-06, EF-04.1) : le robot ne bouge pas, l'erreur et l'étape d'échec sont enregistrées, et retourne False.
        - Si action vaut "turn_left" (EF-03.4) ou "turn_right" (EF-03.5) : fait pivoter le robot de 90° sur place et retourne True.
        - Si action vaut "collect" (RM-07) : ramasse la gemme si la case en contient une, et retourne True.
        - Pour toute autre valeur de action : ne modifie rien sur le robot ni la grille, enregistre l'erreur et l'étape d'échec, et retourne False.
    """
```

## Tests unitaires

### 1.1. Exécution des actions atomiques et gestion des obstacles

**Auteur : Hongkun Yu**

**Contexte :** grille `5 × 5` initialisée avec un robot, des murs, une gemme et une case d'arrivée.

[Code du test unitaire pour la méthode do_action(), commence par ligne 32](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/e9551eda533a6a2f4aa9cfb0e9fb04474cd93912/tests/test_Program.py#L32)

| N° | `action` (Input) | Description (Cas testé) | Output (Résultat attendu) |
|---:|---|---|---|
| 1 | `"forward"` | Case devant libre (`"empty"`, `"gem"` ou `"arrival"`) | `True`, robot avancé d'une case |
| 2 | `"forward"` | Robot au bord de la grille orienté vers l'extérieur (RM-01) | `False`, robot immobile, erreur et étape enregistrées |
| 3 | `"forward"` | Case devant contenant un mur (RM-06) | `False`, robot immobile, erreur et étape enregistrées |
| 4 | `"turn_left"` | Robot orienté `"up"` | `True`, orientation devient `"left"`, position inchangée |
| 5 | `"turn_right"` | Robot orienté `"up"` | `True`, orientation devient `"right"`, position inchangée |
| 6 | `"collect"` | Robot sur une case contenant une gemme (RM-07) | `True`, gemmes collectées +1, gemme retirée |
| 7 | `"collect"` | Robot sur une case vide | `True`, aucune gemme ajoutée |
| 8 | `"jump"` / `""` / `None` | Action inconnue ou invalide | `False`, état du robot inchangé, erreur enregistrée |

# 2. Méthode `run_step_by_step()`

**Auteur : Hongkun Yu**

**Classe :** `Program`

**Fichier de la classe :** `src/model/Program.py`  
**Lien vers la classe :** [run_step_by_step()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/934a2dacd6eb1c4c2bfbcee440296808c6459d41/src/model/Program.py#L183)

## Spécification PRE/POST

```python
def run_step_by_step(self) -> bool:
    """
    Exécute une seule action de base à partir de l'étape courante du programme (EF-03.2, RM-03).

    PRE :
        - Aucune.

    POST :
        - Si le robot est déjà sur la case d'arrivée (RM-08) : ne modifie rien et retourne False.
        - Si l'étape courante est négative ou hors de la liste d'instructions : ne modifie rien et retourne False.
        - Si l'instruction courante est un bloc (répétition ou condition si/sinon, RM-04), exécute une seule action de base à la fois.
        - Passe à l'étape suivante uniquement lorsque l'instruction ou le bloc courant est terminé (ou vide), puis retourne True.
        - Si le robot atteint l'arrivée (RM-08), arrête le bloc courant et retourne True.
        - En cas de bloc invalide, collision avec un mur (RM-06) ou sortie de grille (RM-01) : enregistre l'erreur et l'étape d'échec, ne passe pas à l'étape suivante et retourne False.

    Exceptions :
        - TypeError si l'étape courante n'est pas un entier (ou est un booléen).
        - TypeError si le robot ou le niveau vaut None.
    """
```

## Tests unitaires

### 2.1. Validation de l'exécution pas à pas et des blocs

**Auteur : Hongkun Yu**

**Contexte :** exécution action par action via le bouton « Pas suivant » (EF-03.2).

[Code du test unitaire pour la méthode run_step_by_step(), commence par ligne 106](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/e9551eda533a6a2f4aa9cfb0e9fb04474cd93912/tests/test_Program.py#L106)

| N° | État initial (Input) | Description (Cas testé) | Output (Résultat attendu) |
|---:|---|---|---|
| 1 | `current_step = 0`, instruction simple valide | Exécution normale d'une action | `True`, `current_step` incrémenté de 1 |
| 2 | `current_step = 0`, bloc `[2, "forward"]` (1er appel) | Exécution pas à pas d'un bloc répétition | `True`, 1 seul `"forward"` exécuté, `current_step` reste à `0` |
| 3 | `current_step = 0`, bloc `["wall", ["turn_left"], ["forward"]]` | Exécution d'un bloc conditionnel si/sinon | `True`, 1 action de la branche choisie exécutée |
| 4 | `current_step = 0`, bloc `[0, "forward"]` | Bloc vide (0 répétition) | `True`, `current_step` incrémenté de 1 |
| 5 | `current_step = 0`, action vers un mur (RM-06) ou hors grille (RM-01) | Échec en cours d'exécution | `False`, `current_step` inchangé, erreur et étape enregistrées |
| 6 | `current_step = 0`, bloc invalide (ex. `["wall"]`) | Bloc mal formé | `False`, erreur et étape enregistrées |
| 7 | Robot déjà sur la case d'arrivée (RM-08) | Programme déjà terminé | `False`, état inchangé |
| 8 | `current_step = -1` ou `current_step >= len(instructions)` | Étape hors plage (y compris liste vide) | `False`, état inchangé |
| 9 | `current_step = "0"` / `1.5` / `None` / `True` | Type invalide pour `current_step` | Lève `TypeError` |
| 10 | `robot = None` ou `level = None` | Robot ou niveau non initialisé | Lève `TypeError` |

# 3. Méthode `run_all()`

**Auteur : Hongkun Yu**

**Classe :** `Program`

**Fichier de la classe :** `src/model/Program.py`  
**Lien vers la classe :** [run_all()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/934a2dacd6eb1c4c2bfbcee440296808c6459d41/src/model/Program.py#L293)

## Spécification PRE/POST

```python
def run_all(self) -> bool:
    """
    Exécute toutes les instructions du programme dans l'ordre (EF-03.1, RM-03).

    PRE :
        - Aucune.

    POST :
        - Si la liste d'instructions est vide : ne modifie rien et retourne False.
        - Exécute les instructions les unes après les autres jusqu'à la fin.
        - S'arrête immédiatement et retourne False dès qu'une erreur survient (mur RM-06, sortie de grille RM-01, bloc ou action invalide) ; l'erreur et l'étape d'échec sont enregistrées (EF-04.3, EF-04.4).
        - S'arrête immédiatement et retourne True dès que le robot atteint la case d'arrivée (RM-08).
        - Retourne True si toutes les instructions se terminent sans erreur.

    Exceptions :
        - TypeError si le robot ou le niveau vaut None.
        - TypeError si l'étape courante n'est pas un entier (ou est un booléen).
    """
```

## Tests unitaires

### 3.1. Validation de l'exécution globale du programme

**Auteur : Hongkun Yu**

**Contexte :** exécution complète d'une liste d'instructions via le bouton « Exécution complète » (EF-03.1).

[Code du test unitaire pour la méthode `run_all()`, commence par ligne 233](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/e9551eda533a6a2f4aa9cfb0e9fb04474cd93912/tests/test_Program.py#L233)

| N° | État du programme et du niveau (Input) | Description (Cas testé) | Output (Résultat attendu) |
|---:|---|---|---|
| 1 | Liste d'instructions valides (simples, répétitions, conditions) | Exécution complète sans erreur | `True`, toutes les instructions exécutées |
| 2 | Liste d'instructions atteignant l'arrivée avant la fin (RM-08) | Arrêt dès l'arrivée | `True`, arrêt immédiat sur la case d'arrivée |
| 3 | Liste contenant un déplacement vers un mur (RM-06) | Collision en cours de route | `False`, arrêt immédiat, erreur et étape enregistrées |
| 4 | Liste entraînant une sortie de grille (RM-01) | Sortie des limites de la grille | `False`, arrêt immédiat, erreur et étape enregistrées |
| 5 | Liste d'instructions vide (`[]`) | Programme vide (CA-03.4) | `False`, robot immobile |
| 6 | `robot = None` ou `level = None` | Robot ou niveau non initialisé | Lève `TypeError` |