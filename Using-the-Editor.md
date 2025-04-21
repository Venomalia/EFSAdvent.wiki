This guide explains how to use EFSAdvent to create or modify levels for *Zelda: Four Swords Adventures*.  
The editor provides powerful tools for editing rooms, actors, and map layouts. Below, you will find detailed instructions for each aspect of the editor.

## Editor Overview
![Overview](https://github.com/user-attachments/assets/a2d615ba-7657-4da3-9737-e1272c41c427)

The EFSAdvent interface is divided into 6 main sections:
- **[Menu Bar](#menu-bar): (Red)** Contains options for file management, editing, and viewing.
- **Tabs Panel (Yellow):**
   - **[Map Info](#map-info-tab):** Allows you to set global properties for the map and manage its room layout.
   - **[Tile Sheet](#tile-sheet-tab):** Is used to select and place tiles on the room layers.
   - **[Actors](#actors-tab):** Create and modify Actors in the current room. 
- **Canvas (Blue):** The main workspace for editing rooms, tiles and actors data.
- **[Layer Box](#layer-box) (Bright green):** Allows you to switch between different layers and edit them.
- **Info Box (Violet):** Displays information and important events..
- **Working Directory (Green):** Shows the directory in which the level is located.

---
## Menu Bar
- **File:**
  - **New File:** Creates a new level project.
  - **Open:** Opens an existing level in `.csv` format.
  - **Save as:** Saves the level at the desired location.
  - **Export:**
     - **Level as .arc:** Saves the current level as an `.arc` file, making it ready to be used in the game.
     - **Room as .tmx:** Saves the current room as a [Tiled](https://www.mapeditor.org/) TMX Map.
     - **View as .png:** Saves the current room view as a `.png` file.
     - **Map as .png:** Saves the map layout as a `.png` file.
     - **Map as .png and Actors:** Saves the map layout with Actors as a `.png` file.
     - **All rooms as .png:** Saves the map rooms and layer as a `.png` file.
     - **All rooms as .png and Actors:** Saves the map rooms and layer with Actors as a `.png` file.
  - **Import:**
     - **Room from .tmx:** Import a room from a [Tiled](https://www.mapeditor.org/) TMX Map.
     - **Room:** Import a room from another level.
     - **Actors:** Import the actors from a room from another level and add them to the current one.
  - **Exit:** Closes the editor. Ensure your work is saved before exiting.

- **Edit:**
  - **Undo / Redo:** Reverses or re-applies the last changes made to tiles or areas.

- **View:**
  - **1x Size / 2x Size:** Adjusts the zoom level of the canvas.
  - **Filter Mode:** Changes how the tiles are displayed, choose between Bilinear, Bicubic and Nearest Neighbor.

- **Help:**
  - **About:** Provides information about the editor.
  - **Wiki:** Links to this documentation.
  - **Source Code:** Directs you to the GitHub repository.

---
## Map Info Tab
### Map Properties
- **Start Room X/Y:** Defines the starting coordinates of the player within the level.
- **BG Music:** Sets the initial background music for the map.
- **Tile Sheet:** Specifies which Tile graphics this level uses.
- **NPC Sheet:** Specifies which special Actors graphics this level uses..
- **Overlay:** Determines which overlay filter graphic is placed over the TV screen.
- **Disallow Tingle:** if set to 1, Tingle cannot appear in this level.

### Layout of Rooms in Map
- **Selected Room:** Choose the room to load, set or remove.
- **New:** Creates a new empty room at the current marked location.
- **Remove:** Removes the currently selected room from the map layout.
- **Set:** Sets the selected room number to the marked position in the map layout.
- **Load:** Load the current room to edit it.

![grafik](https://github.com/user-attachments/assets/0bd22b63-d032-4ecf-b642-9b8d1720f384)

---
## Tile Sheet Tab
![Set Tiles](https://github.com/user-attachments/assets/498436a2-abed-4a8b-bd1f-c0aca7949d26)

### Tile Selection
- **Current Tilesheet:** Specifies which Tile graphics this level uses.
- **Tile Brush Size:** Adjust the size of the tile placement tool.
- **Brush:** Paint tiles directly onto the map.
- **Copy/Paste:** Copy an existing section of the map and paste it elsewhere.

### Placing Tiles
1. Select a tile from the sheet or Right-click on the canvas.
2. Use the left mouse button to draw directly on the canvas in the highest selected layer.

### Copy-Paste Tiles
1. Right-click on the canvas, **hold** the right mouse button, and drag across the area you want to copy.
2. Release the right mouse button to copy the selected area.
3. Use the left mouse button to paste the tiles directly onto the canvas, placing them in the topmost selected layer.

![Copy-Paste Tiles](https://github.com/user-attachments/assets/3022bb49-c1ce-4ad7-a85f-64ecb75c3e5e)
---
## Actors Tab
![grafik](https://github.com/user-attachments/assets/89820dbb-798a-4f75-9460-6480806e2640)

- **Actors List: (Green)** Lists all actors in this room and displays them on the canvas when active.
   - **Level Actors selection:** Selects all actors on the selected layer.
   - **Select none:** Unchecked all actors.
- **Actor Attributes: (Red)** Shows and modifies the properties of the selected actor.
   - **Actor:** Specifies the type of actor.
   - **Appear om Layer:** Specifies on which of the layers the actor appears.
   - **Coridinates X/Y:** Defines the position of the actor on the canvas.
   - **Actor variables:** Each actor has 4 bytes of data that determine the behavior, EFSAdvent offers different views and automatically selects the best one for the actor.
   - **Delete:** Deletes the selected actor from the Actor list.
   - **Copy:** Copies the selected actor to the clipboard.
- **Actor information: (Blue)** Displays information about the currently selected Actor and its known Actor variables.

**Right-click on the canvas** to open a **context menu**; the following options appear:
- **Add New Actor:** Inserts a new actor at this location.
- **Paste Here:** Insert the actor that is saved in clipboard at this location.

![grafik](https://github.com/user-attachments/assets/36d4613c-9b1a-4f7e-88e0-454e0ff5244e)

---
## Layer Box
The layer box consists of **16 layers**, whereby the two layers in a row form one of **8 area layers**, which can be further divided into the **bottom** layers and the **top** layer.  
Layers 1-0 and 2-0 are displayed on the **TV** screen all other layers are displayed on the **GBA** screen as required, layers 1-1 and 2-1 are set as **Dark World** and actors on these layers are displayed on the TV as outlines. **Grayed out layers** are present but have no data yet.  
![areas and bottom and top layer](https://github.com/user-attachments/assets/98c0f470-c429-4181-b525-98a8d01bc2fb)

