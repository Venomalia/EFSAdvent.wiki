Welcome to the Getting Started guide for EFSAdvent!  
This section will help you set up the editor and start creating or modifying levels for *Zelda: Four Swords Adventures*.

## Requirements
To use EFSAdvent, make sure your system meets the following requirements:

- **Operating System:** Windows
- **[.NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework):** (should be included by default in Windows 10 and newer).

## Installation

1. **Download the Editor:**
   - Get the latest release from the [GitHub repository](https://github.com/Venomalia/EFSAdvent/releases).
2. **Extract the Files:**
   - The download is a `.zip` file. Extract its contents to a folder of your choice.
   - Locate the file `EFSAdvent.exe` to start the application.

## Importing Levels from the Game
To edit existing levels from *Zelda: Four Swords Adventures* and test your changes you need additional preparations, follow these steps:

### Extract the Game files

1. **Extract the game as folder:**
   - Open [Dolphin](https://de.dolphin-emu.org/download/) and right-click on your version of **Zelda: Four Swords Adventures** in your library.
   - Select `Properties` > `Filesystem`.
   - Right-click the game disc and select `Extract Entire Disc...` to extract the Game as a folder.
   - Save the unpacked game in your bibilotek or where you can easily find it to test your changes later.
   ![Extract the game as folder](https://github.com/user-attachments/assets/2ef66408-2527-404d-ada4-38116d2b0f2c)

2. **Locate Level Files:**
   - Navigate to `files\GC4Sword\Boss`in the extracted folder or `files\GC4Sword_usa\Boss`or `files\GC4Sword_usa\Boss` depending on which version you own. This directory contains the level files:
     - `boss010.arc` (Level 1-1) _Lake Hylia_.
     - `boss011.arc` (Level 1-2) _Cave Of No Return_.
     - `boss012.arc` (Cut level) _The River's Flow_.
     - `boss013.arc` (Level 1-3) _Hyrule Castle_.
     - `boss020.arc` (Level 2-1) _The Coast_, and so on.

3. **Importing Levels Into The Editor:**
     - 'Open the File Sub Menu'
     - 'Click on the Open Option it will open the Windows or Whatever OS your using File Explorer Find and Open File Menu'
     - 'find the arc file you want to open into the editor and hit open and now the level is loaded into the editor have fun making changes :)'

4. **Exporting Levels Out Of The Editor To Play:**
     - 'Open the File Sub Menu'
     - 'Click on the Open Option it will open the Windows or Whatever OS your using File Explorer Find and Save File Menu'
     - 'Click on the arc file you want to replace and hit save then it will replace it in the game filesystem'
     - 'And now your level is in the game now you can play test it and share it with others have fun with whatever you made 👍'

Now that you have EFSAdvent set up, head over to the [Using the Editor](./Using-the-Editor) section to learn about creating and modifying levels in more detail.
- All the steps below are out of date and are here for archive reasons use these steps only if you need the extracted files for other reasons -
3 OLD. **Extract Level ARC Files:**

   - Open [GameCube File Tools](https://github.com/LagoLunatic/GCFT/releases).
   - open the arc file or drag and drop the level you want to change.
   - Click on `Extract All Files From ARC` and create a new folder in which you extract the files.
![Extract All Files From ARC](https://github.com/user-attachments/assets/a7fad483-0bac-4079-84b8-d7c05ec01cd8)

4 OLD. **Extract level file structure:**  
You should now find at least 3 subfolders in your level folder.
- `bin`: Contains actors for each room in this level.
- `map`: Includes level settings and how the individual Rooms are connected to each other.
- `szs`: Contains the tile layout for each room layer.
- `J3D` **(optional)**: Used for level-specific special effects that can only be displayed on the TV.
- `timg` **(optional)**: Stores level-specific textures for special actors that can only be displayed on the TV.

### OLD. Open Level Files in EFSAdvent

1. **Load Files:**
   - Open EFSAdvent an Use the `File` > `Open...`
   - Navigate into the map folder of your extract level.
   - open the `*_1.csv` file to load the single player version or the `*.csv` for the multiplayer version of the level.   
   ![csv files](https://github.com/user-attachments/assets/ec84d63a-825a-4e13-b975-68f801439973)

Now that you have EFSAdvent set up, head over to the [Using the Editor](./Using-the-Editor) section to learn about creating and modifying levels.