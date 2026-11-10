Auteur : M. Ennaciri

Méthode appartenant à la classe Grid

def set_element_position(self, row: int, col: int, new_type: str = "empty") -> str:

    """
    Positionne un élément sur la grille à partir de ses coordonnées.

    PRE:
        - row et col sont des entiers correspondant à des indices
        valides dans les limites de la grille.
        - La cellule située aux coordonnées (row, col) est vide.
        - new_type est une clé existante dans le dictionnaire
        dico_type_cells.

    POST:
        - Si new_type est différent de "empty", le type de la
        cellule est modifié avec new_type.
        - Si new_type vaut "empty", la cellule n'est pas modifiée.
        Retourne une chaîne de caractères au format "| valeur |"
        correspondant au type de la cellule.
    """
[code de la méthode set_element_position()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/929656ab18ae8d35f4390dc547c52a6dc84e0e1e/src/main.py#L76)

# Tests unitaires — `set_element_position()`

## 1. Tests de validation des coordonnées `row et col`

**Contexte :** grille de 5 × 5, avec des indices commençant à 0. Les coordonnées valides vont de `(0,0)` à `(4,4)`.

| N° | `row`(Input) | `col`(Input) | Output(Résultat) 
|---:|---:|---:|---|
| 1 | `0` | `0` | `True`
| 2 | `4` | `4` | `True` 
| 3 | `4` | `2` | `True` 
| 4 | `5` | `5` | `False` 
| 5 | `19` | `23` | `False`
| 6 | `-1` | `2` | `False` 
| 7 | `2` | `-1` | `False` 
| 8 | `"1"` | `"2"` | `TypeError` ou `False`
| 9 | `3.0` | `2` | `TypeError` ou `False` 
| 10 | `None` | `2` | `TypeError` ou `False` 

## 2. Tests de validation du type de cellule (`new_type`)

| N° | `new_type` | Résultat attendu 
|---:|---|---
| 1 | `"gem"` | `True` |
| 2 | `"mur"` | `True` |
| 3 | `"empty"` | `True`| 
| 4 | `"jocker"` | `False`| 
| 5 | `"34"` | `False` |
| 6 | `""` | `False` |
| 7 | `"g" + "em"` | `False` | 
| 8 | `None` | `TypeError` ou `False` | 
| 9 | `34` | `TypeError` ou `False` | 
| 10 | `"GEM"` | `True` | 

## 3. Tests unitaires de `set_element_position()`

**Précondition :** la grille est initialisée, les coordonnées sont valides et la cellule ciblée est vide.

| N° | `row` | `col` | `new_type` | Résultat attendu |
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


**Attention :** les résultats `False` et `TypeError`  sont des comportements possibles lors de l'implémentation des choix seront fait.



Méthode appartenant à la classe : grid


def get_init_grid(self):
    """
    Initialise et crée les cellules de la grille.

    PRE:
        width et height sont de type integer compris entre 5 et 10
        inclus, conformément à la règle RM-01.
        L'objet Grid doit être correctement initialisé avec ses dimensions.

    POST:
        self.grid est une grille à deux dimensions contenant
        width x height cellules de type Cell.
        Chaque cellule est initialisée avec le type "empty".
        Chaque cellule possède une position correspondant à ses
        coordonnées dans la grille.
        Retourne la grille initialisée de type Grid.
    """
[code de la méthode get_init_grid()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/929656ab18ae8d35f4390dc547c52a6dc84e0e1e/src/main.py#L58)


def display_level(self):
    """Affiche le niveau en cours.

    PRE:
        L'objet Level doit être correctement initialisé.
        Les attributs title, instructions_count et
        max_instructions doivent être accessibles.
        La grille du niveau doit être initialisée.

    POST:
        Ne retourne aucune valeur (None).
        Affiche dans la console :
            - Le titre du niveau.
            - Le nombre d'instructions utilisées et le maximum autorisé.
            - Les instructions disponibles.
            - Le plateau de jeu avec les gemmes positionnées,
              ainsi que les cases de départ et d'arrivée.
            - Les options de lancement complet et de
              pas suivant(pas à pas).
    """

[code de la méthode display_level()](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/929656ab18ae8d35f4390dc547c52a6dc84e0e1e/src/main.py#L131)
