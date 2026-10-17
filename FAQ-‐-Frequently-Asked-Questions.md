# Which functions are not supported by EFSAdvent?
While EFSAdvent is a powerful tool for working with levels and their structures, there are certain features it does not support yet.  
Below is a list of unsupported features and alternative tools you can use:

---
### Editing Textures and Images
The game saves all image files such as menu graphics, icons, level titles and special actors as `.bti` files.

- **File Locations**:
  - **timg folder:** In most `.arc` files there is a `timg` folder where all `.bti` files used by the level or screen are located.

- **Recommended Tool**: [GameCube File Tools](https://github.com/LagoLunatic/GCFT/releases).

![grafik](https://github.com/user-attachments/assets/fbbb8865-8224-44d3-985b-02818e2be7fd)
---
### Editing In-Game Text and Dialogs
In-game text such as dialog, descriptions, and UI elements are saved in a `.bmg` file.  

- **File Locations**:  
  - **Japanese Texts (NTSC-J)**: `files\GC4Sword\msgjp.arc\bmg\gc_four_swords_text_jp.bmg`.  
  - **English Texts (NTFC)**: `files\GC4Sword_usa\msgus.arc\bmg\gc_four_swords_text_us.bmg`.  
  - **English Texts (Pal)**: `files\GC4Sword_pal\msgEnglish.arc\gc_four_swords_text_english.bmg`.  

- **Recommended Tool**: [Wiimms SZS Tools](https://szs.wiimm.de/download.html).

---
### Editing 3D Models and Effects
3D models, special effects, and visual data for levels are stored in `.bmd` and `.btk` files.

- **File Locations**:
  - **j3d folder:** In most `.arc` files there is a `J3D` folder where all `.bmd` and `.btk` files used by the level are located.

- **Recommended Tool**: [BrawlCrate](https://github.com/soopercool101/BrawlCrate/releases), [GameCube File Tools](https://github.com/LagoLunatic/GCFT/releases).

---
### Editing Sprites, Tilesets and Palettes 
All sprites, tilesets and palettes use a standard **4bpp GBA** format. Sprites and tilesets are located in `sch` folder and sprites `scl` folder in `data.arc`.

- **File Locations**:
  - **NTSC-J**: `files\GC4Sword\data.arc`.  
  - **NTFC**: `files\GC4Sword_usa\data.arc`.  
  - **Pal**: `files\GC4Sword_pal\data.arc`. 

- **Recommended Tool**: [GBA Graphics Editor](https://github.com/laqieer/GBA_Graphics_Editor/releases).

--- 
### How to Extract Level Arc Files
Step 1 **Extract Level ARC Files:**
   - Open [GameCube File Tools](https://github.com/LagoLunatic/GCFT/releases).
   - Open the RARC Archives Sub Menu and click `Import RARC` and select the level arc file or drag and drop the level arc file you want to change.
   - Click on `Extract All Files From RARC` and create a new folder in which you extract the files.
![Extract All Files From ARC](https://github.com/user-attachments/assets/a7fad483-0bac-4079-84b8-d7c05ec01cd8)

Step 2 **Extract level file structure:**  
You should now find at least 3 subfolders in your level folder.
- `bin`: Contains actors for each room in this level.
- `map`: Includes level settings and how the individual Rooms are connected to each other.
- `szs`: Contains the tile layout for each room layer.
- `J3D` **(optional)**: Used for level-specific special effects that can only be displayed on the TV.
- `timg` **(optional)**: Stores level-specific textures for special actors that can only be displayed on the TV.

---

## Why are these features unsupported?
EFSAdvent focuses on the editing of levels. Support for every file format used by the game would make the tool more complex and is currently beyond its scope. Instead, it is recommended to use specialized tools that are designed for specific file types and editing tasks.

# Why Do Most Levels Have 8 Tiles Beneath the Map?
Each room layer is 32x32 tiles in size, but only 32x24 tiles are visible on the TV screen. It is likely that the original level designers used the extra 8 tiles as a buffer zone or spacer to better estimate and align the level’s overall layout.  
![8 bushes](https://github.com/user-attachments/assets/fd3b40ad-1c37-4089-b5eb-ab9b977b0144)


# Have more questions?
If you need additional help or have further questions, feel free to reach out via the [GitHub](https://github.com/Venomalia/EFSAdvent/issues/new) or join our community on [Discord](https://discord.gg/G2FhAdf5pR).