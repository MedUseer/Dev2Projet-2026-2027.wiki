# Spécifications et tests unitaires – Classe `Grid`

Cette page présente les différentes spécifications **PRE/POST** des méthodes  pour la classe `Grid` ainsi que les jeux de données (inputs/outputs) et les tests unitaires associés. Il y a 4 réalisation de spec pre/post.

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

# 2. Méthode `init_grid()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Grid`

**Fichier de la classe :** `src/model/Grid.py`
**lien vers la classe  :** [cliquer ici pour afficher la classe ](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d16db9b8f8e0396747505e4bc6e3d65bdfb11a46/src/model/Grid.py#L5)

## Spécification PRE/POST

```python
def init_grid(self) -> None:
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


# 3. Méthode `set_element_grid()`

**Auteur : Mehdi Ennaciri**

**Classe :** `Grid`

**Fichier de la classe :** `src/model/Grid.py`
**lien vers la classe  :** [cliquer ici pour afficher la classe ](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/d16db9b8f8e0396747505e4bc6e3d65bdfb11a46/src/model/Grid.py#L5)
## Spécification PRE/POST

```python
def set_element_grid(self, row: int, col: int, type_cell: str) -> None:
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

