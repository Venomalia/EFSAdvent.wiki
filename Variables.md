In Zelda: Four Swords Adventures, **Variables** control many interactions and events within levels. They are essential for setting conditions, triggering events, and determining actor behavior.  
There are three main types of variables, each serving a different purpose:
- Actor Variables
- Local Variables (Room)
- Global Variables (Map)

## Actor Variables
**Actor Variables** are specific pieces of data that **define the behavior of individual Actors** (e.g., switches, doors, chests, enemies). Each actor has 4 bytes of data, which form up to 8 variables depending on the actor type or behavior.

#### Functionality:
- To set the **type** or **appearance** of an actor (e.g., the color for a Sword Soldier).
- To determine **length** or **size**, as seen with a door.
- To specify which local variables are **set** by this actor.
- To specify which local variables **activate** this actor.

## Local variables (Room)
**Local Variables** are variables that are valid **within a single room**. They allow for room-specific events and actions to be controlled.
There are **31** local variables per room, each of which can be either **on** or **off**.

#### Functionality:
- Local variables can be **set** or **retrieved** by specific actors.

#### Example Usage of Local Variables
- Open a door to access the next room when a switch has been pressed.
- Make a treasure chest appear after a torch has been lit.

## Global variables (Map)
**Global Variables** are variables that persist **across all rooms** within a level. They are used for events or conditions that need to be checked or triggered across multiple rooms.
There are **31** global variables per map, each of which can be either **on** or **off**.

#### Functionality:
- Global variables can only be **set** by a **Global Switch (GLBS)** actor.
- They can be **retrieved** by a **Local Switch (LCLS)** actor to set a local variable.

#### Example Usage of Local Variables
- Open a path when a puzzle has been solved in another room.

## Tutorial

### Turning on a Torch with a Switch
This tutorial walks you through the process of linking a **Switch** (SWTH) to a **Torch** (TRCH) so that the torch lights up when the switch is activated.

1. Place the Tiles
Select the Tile Sheet tab in the left panel and place a **torch** and a **switch** tile on the canvas.  
![torch and a switch tile](https://github.com/user-attachments/assets/5692ab40-4d3f-4467-a6bc-c4a0b6363c67)
2. Place the Actors
Open the Actors Tab and Right-click on the canvas to add a new Actors, add a **SWTH**(switch) and **TRCH**(torch) a Actor.  
![SWTH and TRCH a Actor](https://github.com/user-attachments/assets/acaa8900-6086-4d84-9d89-57830d522735)
3. Configure the Actor Variables
Select the **SWTH** Actor in the canvas and set **Variable 1a** to 1 and do the same with the **TRCH** Actor.  
![Set Actor Variables 1a](https://github.com/user-attachments/assets/dd3ecebf-3af0-46ca-a63c-45bf9cbd2154)
#### Result
![Switching on the torch with a switch](https://github.com/user-attachments/assets/715e8686-ba4a-4184-9076-c1a517228255)
