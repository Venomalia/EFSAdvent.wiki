Welcome to the Getting Started guide for EFSAdvent!  
This section will help you set up the editor and start creating or modifying levels for *Zelda: Four Swords Adventures*.

## Requirements
To use EFSAdvent, make sure your system meets the following requirements:

- **Operating System:** Windows
- **[.NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework):** (should be included by default in Windows 10 and newer).


## Installation

### 1. Download EFSAdvent

Download the latest release from the [EFSAdvent GitHub repository](https://github.com/Venomalia/EFSAdvent/releases).

Extract the downloaded `.zip` archive to a folder of your choice. Then run `EFSAdvent.exe`.

### 2. Extract the Game Files

To edit existing levels, EFSAdvent requires an extracted copy of the game files.

1. Open [Dolphin](https://de.dolphin-emu.org/download/) and locate **The Legend of Zelda: Four Swords Adventures** in your game library.
2. Right-click the game and select **Properties**.
3. Open the **Filesystem** tab.
4. Right-click the game disc and select **Extract Entire Disc...**.
5. Extract the game to a folder where you can easily access it later. This folder can also be used by Dolphin to test your changes.

![Extract the game as folder](https://github.com/user-attachments/assets/2ef66408-2527-404d-ada4-38116d2b0f2c)

### 3. Select the Game Data

On first launch, select `data.arc` from the GC4Sword folder of your extracted game files.

Depending on the game version, the folder may be named `GC4Sword_usa`.

### 4. Locate the Level Files

The level files are located in the `Boss` directory of the extracted game:

- `files\GC4Sword\Boss`
- `files\GC4Sword_usa\Boss`

The exact path depends on the version of the game you are using.

Some of the level files include:

| File | Level |
|---|---|
| `boss010.arc` | Level 1-1 — *Lake Hylia* |
| `boss011.arc` | Level 1-2 — *Cave of No Return* |
| `boss012.arc` | Cut level — *The River's Flow* |
| `boss013.arc` | Level 1-3 — *Hyrule Castle* |
| `boss020.arc` | Level 2-1 — *The Coast* |
| ... | ... |

You can now open and edit these levels with EFSAdvent.

For more information about creating and modifying levels, see [Using the Editor](./Using-the-Editor).