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

# Diagramme de séquence — F-03 et F-04 « Exécution du programme »

### auteurs: Maxime et Hongkun
```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant Console as :Console
    participant Program as :Program

    %% Mode Pas-à-Pas
    Player->>Console: player run the program (step-by-step)
    Console->>Program: run_step_by_step()
    activate Program
    Program-->>Console: bool
    deactivate Program
    Console-->>Player: display the actions or error message

    %% Mode Global (Tout exécuter)
    Player->>Console: player run the program (all)
    Console->>Program: run_all()
    activate Program
    Program-->>Console: bool
    deactivate Program
    Console-->>Player: display the final state or the step that stop


```