This guide explains how to use EFSAdvent to create or modify levels for *Zelda: Four Swords Adventures*.  
The editor provides powerful tools for editing rooms, actors, and map layouts. Below, you will find detailed instructions for each aspect of the editor.

## Editor Overview

<img width="957" height="607" alt="Overview" src="https://github.com/user-attachments/assets/5ce23455-96c9-43cf-b8ab-70fb6c6c5d9d" />


The EFSAdvent interface is divided into 6 main sections:
- **[Menu Bar](#menu-bar): (Red)** Contains options for file management, editing, and viewing.
- **Tabs Panel (Yellow):**
   - **[Map Info](#map-info-tab):** Allows you to set global properties for the map and manage its room layout.
   - **[Tile Sheet](#tile-sheet-tab):** Is used to select and place tiles on the room layers.
   - **[Stamps](#stamps-tab):** is used to select and place stamps of multiple tiles on the room layers.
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
     - **Room as .tmx:** Saves the current room as a [Tiled](https://www.mapeditor.org/) TMX Map.
     - **View as .png:** Saves the current room view as a `.png` file.
     - **Map as .png:** Saves the map layout as a `.png` file.
     - **All rooms as .png:** Saves the map rooms and layer as a `.png` file.
  - **Import:**
     - **Room from .tmx:** Import a room from a [Tiled](https://www.mapeditor.org/) TMX Map.
     - **Room:** Import a room from another level.
     - **Actors:** Import the actors from a room from another level and add them to the current one.
  - **Exit:** Closes the editor. Ensure your work is saved before exiting.

- **Edit:**
  - **Undo / Redo:** Reverses or re-applies the last changes made to tiles or areas.
  - **Newer Versions of the editor added in these new options:**
    - **Automatic set tile actors:** it turns on or off the feature in the editor to place actors that are needed for some tiles to have a function like switches being able to be pressed or some doors with adding in the needed door actor to work and more
    - **Mirror room** it mirrors the whole room's tiles to make a flipped version of the loaded room

- **View:**
  - **1x Size / 2x Size:** Adjusts the zoom level of the canvas.
  - **Filter Mode:** Changes how the tiles are displayed, choose between Bilinear, Bicubic and Nearest Neighbor.
  - **Newer Versions of the editor added in these new options:**
  - **View Overlays:** it turns on and off Overlays being displayed in the level over the room in the editor.
  - **Actors:** Change how the actors are displayed, choose between these options.
    - **Auto-Select:** it turns on or off auto select actor feature that make selecting actors more easy.
    - **Display Variables:** it turns on or off the feature to see multiple actor variables like local variable and more there is many variables to see.

- **Help:**
  - **About:** Provides information about the editor.
  - **Wiki:** Links to this documentation.
  - **Source Code:** Directs you to the GitHub repository.

## Map Info Tab
- **in newer versions of the editor you can select between the multi player and single player version of the levels with new buttons**

### Map Properties
- **Start Room X/Y:** Defines the starting coordinates of the player within the level.
- **Tile Sheet:** Specifies which Tile graphics this level uses.
- **BG Music:** Sets the initial background music for the level/map.
- **Overlay:** Determines which overlay filter graphic is placed over the TV screen.
- **NPC Sheet:** Specifies which special Actors graphics this level uses.
- **Disallow Tingle:** if set to 1, Tingle cannot appear in this level.
- **E3 Banner:** Sets the E3 Banner for the level it is a unused feature? so you can keep it at 0 if wanted but it would be nice if people messed with it more though to learn more about it don't have to though up to you if you want to.
- **Unknown:** Sets something for the level not sure what though it needs more research so keep it at 0 or whatever value it is on the level if wanted if you don't want to Research it even if we need people to research/test it so we find out what it does careful with it though may cause level crashes or other strange things to happen also it maybe related to the unused Vatti Reaper Actor as maybe a timer?.

### Layout of Rooms in Map
- **Selected Room:** Choose the room to load, set or remove.
- **New:** Creates a new empty room at the current marked location.
- **Remove:** Removes the currently selected room from the map layout.
- **Set:** Sets the selected room number to the marked position in the map layout.
- **Load:** Load the current room to edit it.


![Map Info](https://github.com/user-attachments/assets/094b9fb7-5954-4881-8a3b-6ccf9a52692b)

---
## Tile Sheet Tab


![Set Tiles](https://github.com/user-attachments/assets/80e20e03-f1bf-4e6e-95ba-071bb586f3a8)

### Tile Selection
- **Tile Brush Size:** Adjust the size of the tile placement tool.
- **Mirror:** Mirrors/Flips the tiles the other way by changing the tile to the flipped version this works with multiple selected tiles too

### Placing Tiles
1. Select a tile from the sheet or Right-click on the canvas.
2. Use the left mouse button to draw directly on the canvas in the highest selected layer.

### Copy-Paste Tiles
1. Right-click on the canvas, **hold** the right mouse button, and drag across the area you want to copy.
2. Release the right mouse button to copy the selected area.
3. Use the left mouse button to paste the tiles directly onto the canvas, placing them in the topmost selected layer.

![Copy-Paste Tiles](https://github.com/user-attachments/assets/3022bb49-c1ce-4ad7-a85f-64ecb75c3e5e)

---
## Stamps Tab


![Stamps Tab](https://github.com/user-attachments/assets/25214140-04c8-4b40-923f-35a73dd1eae1)

### Stamp Selection
- **Save:** Saves you're custom made stamp to the editor.
- **Delete:** Deletes the stamp selected that can be a premade stamp or a custom made stamp.
- **Mirror:** Mirrors/Flips the tiles in the stamp the other way by changing the tiles to the flipped version

### Placing Stamps
1. Select a stamp from the sheet.
2. Use the left mouse button to draw directly on the canvas in the highest selected layer.

### Making Custom Stamps
1. Use the right mouse button to select tiles like you would with copying tiles to select tiles for the custom stamp
2. Then click the Save button and then it opens a create a new stamp menu
3. Enter in a name then hit the Ok button and you have saved a new custom stamp to the editor now you can use it anytime like premade stamps

![Stamps Tab Save New Custom Stamp](https://github.com/user-attachments/assets/c2060de6-d357-4649-abff-a0ac94989188)
![Stamps Tab Menu New Custom Stamp Made](https://github.com/user-attachments/assets/bb98847a-4573-4b1c-b6e0-5b57f937a877)

---
## Actors Tab
![Actors Tab](https://github.com/user-attachments/assets/3aeda958-4355-44ba-8e5f-66856d814522)
![Actors Tab Old](https://github.com/user-attachments/assets/87f0bb9b-e51c-4330-8fda-2024a0a9958d)

- **Actors List: (Green)** Lists all actors in this room and displays them on the canvas when active.
   - **Level Actors selection:** Selects all actors on the selected layer.
   - **Select none:** Unchecked all actors.
- **Actor Attributes: (Red)** Shows and modifies the properties of the selected actor.
   - **Actor:** Specifies the type of actor.
   - **Appear on Layer:** Specifies on which of the layers the actor appears.
   - **Coordinates X/Y:** Defines the position of the actor on the canvas.
   - **Actor variables and Fields:** Each actor can have additional variables that determine the behavior of the actor, for known properties can be edited via the fields.
   - **Delete:** Deletes the selected actor from the Actor list.
   - **Copy:** Copies the selected actor to the clipboard.

**Right-click on the canvas** to open a **context menu**; the following options appear:
- **Paste Here:** Insert the actor that is saved in clipboard at this location.

<img width="177" height="218" alt="grafik" src="https://github.com/user-attachments/assets/b7cfab0e-7129-4909-8d25-16c896cd8353" />

---
## Layer Box
The layer box consists of **16 layers**, whereby the two layers in a row form one of **8 area layers**, which can be further divided into the **bottom** layers and the **top** layer.  
Layers 1-0 and 2-0 are displayed on the **TV** screen all other layers are displayed on the **GBA** screen as required, layers 1-1 and 2-1 are set as **Dark World** and actors on these layers are displayed on the TV as outlines. **Grayed out layers** are present but have no data yet.  
![areas and bottom and top layer](https://github.com/user-attachments/assets/98c0f470-c429-4181-b525-98a8d01bc2fb)

---
### Importing and Exporting Levels

1. **Importing Levels Into The Editor:**
     - 'Open the File Sub Menu'
     - 'Click on the Open Option it will open the Windows or Whatever OS you're using File Explorer Find and Open File Menu'
     - 'find the arc file you want to open into the editor and click open or click the file two times and now the level is loaded into the editor'
     - 'have fun making changes :)'

2. **Exporting Levels Out Of The Editor To Play:**
     - 'Open the File Sub Menu'
     - 'Click on the Open Option it will open the Windows or Whatever OS you're using File Explorer Find and Save File Menu'
     - 'Click on the arc file you want to replace and click save or click the file two times then it will replace it in the games filesystem'
     - 'And now your level is in the game now you can play test it and share it with others have fun with whatever you made 👍'

3. **Playing them levels in game:**
     - 'Locate the main.dol File inside of you're Exported Zelda Four Swords Adventures Files and Open it in the Dolphin Emulator'
     - 'And the Dolphin Emulator will see it as a ISO and Run the Game with the Exported Files so you don't have to Compress the Files back into a ISO'
     - 'Hope you have fun with what you made and that this tutorial was useful to you 😄'

---
## Removed Features here for Archiving
- ** Menu Bar:**
     - **Export:**
     - **In older versions of the EFSAdvent Level Editor there used to be a Level as .arc menu option it was removed in newer versions, But here is info about it for archive reasons
     - **Level as .arc:** Saves the current level as an `.arc` file, making it ready to be used in the game.**

- **Tile Sheet Tab:**
- **in older versions of the editor you could save layers using a button Save Layers it was cut in later versions of the editor since the layers are saved with the whole level instead.

![Set Tiles Old](https://github.com/user-attachments/assets/498436a2-abed-4a8b-bd1f-c0aca7949d26)

- ** Tile Selection:**
- **In older versions there used to be these menu options they were removed in newer versions but there are here for archive reasons:**

     - **Current Tilesheet:** Specifies which Tile graphics this level uses.
     - **Brush:** Paint tiles directly onto the map.
     - **Copy/Paste:** Copy an existing section of the map and paste it elsewhere.

---

