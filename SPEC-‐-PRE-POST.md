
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

**Auteur : Mehdi Ennaciri**
**Précondition :** la grille est initialisée, les coordonnées sont valides et la cellule ciblée est vide.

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

**Auteur : Mehdi Ennaciri**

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

| N° | Input / Situation testée | Output (Résultat attendu) |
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


