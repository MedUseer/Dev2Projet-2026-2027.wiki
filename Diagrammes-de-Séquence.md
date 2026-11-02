# Diagramme de séquence — F-01 « Affichage du niveau »

```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant InterfaceTUI as :InterfaceTUI
    participant GameInterface as :GameInterface

    Player->>InterfaceTUI: the player start a level
    InterfaceTUI->>GameInterface: display_level()
    activate GameInterface
    GameInterface->>GameInterface: display_grid()
    GameInterface-->>InterfaceTUI: level data
    GameInterface-->>InterfaceTUI: level grid
    deactivate GameInterface
    InterfaceTUI-->>Player: displays the level
```
Auteur: Mehdi

# Diagramme de séquence — F-02 « Construction du programme »


```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant InterfaceTUI as :InterfaceTUI
    participant Program as :Program

    %% 1. Ajout d'une instruction
    Player->>InterfaceTUI: player add an instruction
    InterfaceTUI->>Program: add_instruction(instruction_type, level)
    activate Program
    Program-->>InterfaceTUI: bool
    deactivate Program
    InterfaceTUI-->>Player: display if it's added or not

    %% 2. Déplacement d'une instruction
    Player->>InterfaceTUI: player move an instruction
    InterfaceTUI->>Program: move_instruction(from_instruction_name, to_instruction_name)
    activate Program
    Program-->>InterfaceTUI: bool
    deactivate Program
    InterfaceTUI-->>Player: display if it's moved or not

    %% 3. Suppression d'une instruction
    Player->>InterfaceTUI: player delete an instruction
    InterfaceTUI->>Program: remove_instruction(instruction_name, level)
    activate Program
    Program-->>InterfaceTUI: bool
    deactivate Program
    InterfaceTUI-->>Player: display if it's removed or not

```
auteur: Robin

# Diagramme de séquence — F-03 et F-04 « Exécution du programme »


```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant InterfaceTUI as :InterfaceTUI
    participant Program as :Program

    %% Mode Pas-à-Pas
    Player->>InterfaceTUI: player run the program (step-by-step)
    InterfaceTUI->>Program: run_step_by_step()
    activate Program
    Program-->>InterfaceTUI: bool
    deactivate Program
    InterfaceTUI-->>Player: display the actions or error message

    %% Mode Global (Tout exécuter)
    Player->>InterfaceTUI: player run the program (all)
    InterfaceTUI->>Program: run_all()
    activate Program
    Program-->>InterfaceTUI: bool
    deactivate Program
    InterfaceTUI-->>Player: display the final state or the step that stop


```
auteurs: Maxime et Hongkun