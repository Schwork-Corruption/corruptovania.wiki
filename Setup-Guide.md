> [!Important]  
> **This guide is intended for the [Metroid Prime Randomizer Discord Server](https://discord.com/invite/WWGcay6).**  
> You will need to join that server to download required files.  

While Corruptovania can create randomized seeds for Metroid Prime 3: Corruption, it requires a seperate program to patch the game:  
Use Corruptovania to create a seed/layout, use the MP3Randomizer patcher to patch the game with that seed/layout.  

As Corruptovania is an unofficial fork of Randovania, do not expect official support for this. That said, you may ask for help with setting up or playing the Randomizer in [#corruption-help](https://discord.com/channels/458432177223368704/772884568679383080).  


If you're looking for a video guide, see [Schwartz Ghandi's video](https://www.youtube.com/watch?v=BGKt6qHWGjA).  
(Do note that this video references the older versions of Randovania - you will want to follow this with Corruptovania instead of Randovania.)    
  
This guide assumes that you are using Windows 10 or later. This guide will be using the USA copy of the game (RM3E01).  
(Note: The Trilogy version of Prime 3 will not work.)  
| Contents  
|-----------|
|**__[First-Time Setup](#First-Time-Setup)__**<br>These steps should only be needed to done once for the first-time setup. |
|**__[Optional Addons](#Optional-Add-Ons)__**<br>Additional patches and tools for Corruption Randomizer |
|**__[Randomizing the Game](#Randomizing-the-Game)__**<br>You'll need to do perform these steps each time to generate a new seed to play. |
|**__[(Optional) Making a Game Image to Play on Console](#Optional-Making-a-Game-Image-to-Play-on-Console)__**<br>Only needed if you want to build WBFS images to play the randomized game on a real Wii with a game loader.|

## First-Time Setup
These steps should only be needed to done once for the first-time setup:

### Downloads and Installation 
- Dump your ISO image of the Metroid Prime 3: Corruption from disc.  
You can follow [these instructions](<https://wii.guide/dump-games.html>) to obtain the game's ISO image using a Wii.

- Download [the latest Corruptovania release](https://github.com/Schwork-Corruption/corruptovania/releases) and extract its files.  

- Download [Gollop's MP3Randomizer.7z 0.4.1. in #corruption-general](https://discord.com/channels/458432177223368704/758832290838216704/782198313263956029) and    
**extract the files to a new folder named `MP3Randomizer`**

- Download [Mp3RandomizerMBBFix.7z in #corruption-help](https://discord.com/channels/458432177223368704/772884568679383080/838810647290445824).  
(This is needed to fix an issue when Morph Ball Bombs are a starting item but are missing in game.)

### Setting up MP3Randomizer
- Navigate to the MP3Randomizer folder

- Place your Corruption ISO in the iso folder, named as `mp3.iso`

- Run `ExtractIso.bat`

- Run `RemoveAttractVideos.bat`

- Replace the `MP3Randomizer.exe` in the MP3Randomizer folder with the updated one from **Mp3RandomizerMBBFix.7z**.
  
  
With the set-up complete, now is a good time to install [MP3Update](#Optional-Add-Ons).
## Optional Add-Ons
Additional patches and tools for Corruption Randomizer

| Addon | Description | Links |
|-------|-------------|-------|
| [**__MP3Update__**](https://github.com/MrMiguel211/MP3Update)<br>(Strongly Recommended) | Randomizer-related fixes and improvement patches for Corruption. Install to the MP3Randomizer folder.<br>Lists of changes can be found on the [Releases page](https://github.com/MrMiguel211/MP3Update/releases)| [Home](https://github.com/MrMiguel211/MP3Update)<br>[Download](https://github.com/MrMiguel211/MP3Update/releases)  |
| [**__Corruption Save Location Patcher__**](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher)  | On its own, Corruption Randomizer uses the same save slots as the vanilla Corruption game. To have the randomized game save to its own seperate save slots, you can use this patcher.<br>Can be used in conjuction with [these batch scripts](#Batch-Scripts-to-Build-an-WBFS-or-CISO-Image-with-SaveLocationPatcher) to conveniently patch the save slot location and create a WBFS or CISO (compressed ISO) image in one go | [Home](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher)<br>[Download](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher/releases) |
| [**__MPItemTracker__**](https://github.com/UltiNaruto/MPItemTracker) | An automatic item tracker that can be used with Corruption Randomizer in Dolphin. | [Home](https://github.com/UltiNaruto/MPItemTracker)<br>[Download](https://github.com/UltiNaruto/MPItemTracker/releases) | |
| [**__Wiimms ISO Tools__**](#wit-method-to-build-a-wbfs-image) | Only needed if you want to build WBFS images to play the randomized game on a real Wii with a game loader.<br>See [WIT Method to Build a WBFS Image](#wit-method-to-build-a-wbfs-image)<br>*This is **not** needed if you will be playing on Dolphin Emulator or the PrimeHack fork.* | [Home](https://wit.wiimm.de/wit/)<br>[Download](https://wit.wiimm.de/download.html) |
*** 

## Randomizing the Game
These are the steps to actually randomize the game.
You'll need to do perform these steps each time to generate a new seed:

### Generating a Seed with Corruptovania
- Launch Corruptovania Dev and generate a seed for Metroid Prime 3: Corruption:  
`Games` tab → `Metroid Prime 3: Corruption` → `Play` → (Select or make a new preset) → `Generate`  

- When the game finishes generating, in the Game Details window, click `Export Game`.

- A new window will open. Copy the commands text to your clipboard. (The command text will start with `set seed=`...)  
![285490900-f2a721d3-3fcb-4b76-979c-e2e7c8942412](https://github.com/Schwork-Corruption/corruptovania/assets/15365192/a8763e43-0128-4a83-8b80-158ac14a8fcc)

- You may also want to `Save Spoiler`, as the spoiler file is not automatically saved.  

### Patching the Game with MP3Randomizer
- Navigate to the MP3Randomizer folder

- Open **RandomizePacks.bat** with a text editor. (Right click `RandomizePacks.bat` → `Edit`)  
![285494471-64f1330b-fd5b-45b8-82fd-a43ffa6235ef](https://github.com/Schwork-Corruption/corruptovania/assets/15365192/aff56014-1162-47e5-8581-8416b913dd14)

- Highlight the lines starting with `set seed=""` to the end of `set "random_welding_colors=false"`
  - This should the first 5 lines in the file.  
![285492082-a5739305-edc5-4682-8a50-de5f5e24993c](https://github.com/Schwork-Corruption/corruptovania/assets/15365192/eccf9e9c-ee94-4619-9938-94fc6853a7cb)


- Paste the copied commands text from earlier over the highlighted selection.  

- Save the file (`File` → `Save`)

- Run `RandomizePacks.bat`

- You can now load the randomize game directly from the files with Dolphin.  
In Dolphin,  
`File` → `Open` and then select `MP3Randomizer\game_files\DATA\sys\main.dol`

Season to taste, enjoy.

***

## **(Optional) Making a Game Image to Play on Console**
Corruption Randomizer can be played on a real [homebrew-enabled Wii or Wii U (Wii Mode)](https://wii.hacks.guide/) with a [game loader](https://wii.hacks.guide/wii-loaders) if the game is rebuilt to a WBFS or ISO image.  
This may also useful if you'd like to store different copies of randomized games.  

### WIT Method to Build a WBFS Image
Recommended for use with a game loader on a real Wii.

- **First-Time Setup**  
These steps should only be needed to done once.
  - Visit [WIT Downloads](<https://wit.wiimm.de/download.html#os-cygwin64>) and download the latest release for *Cygwin/64-bit (Windows)* 
  - Extract it
  - In the extracted folder, run *windows-install.exe*
- **After Randomizing the Game**
  - Run `CreateWBFS.bat`
  - The new randomized RM3E01.wbfs will be in the *MP3Randomizer\wbfs\Metroid Prime 3 - Corruption [RM3E01]* folder
  - It's recommended to use a USB drive or SD Card that is formatted as FAT32 with a Wii. However, FAT32 cannot hold files that are larger than 4GB. You may need to use a tool, such as [Wii Backup Manager](https://wii.guide/wiibackupmanager.html), to split the large WBFS file into multiple smaller parts.
 
### NODTool Method to Build an ISO Image 
*Only use this method if your USB drive or SD card is formatted as NTFS and can handle files bigger than 4GB.*  
A copy of NODTool is included, so there is no need for additional downloads.  

* **After Randomizing the Game**
  - Launch Command Prompt
  - `cd` to the MP3Randomizer folder
  - Run
  ```.\nodtool\nodtool.exe makewii ".\game_files" ".\wbfs\Metroid Prime 3 - Corruption [RM3E01]\RM3E01.iso"```  
![285496655-4ce2dbfd-3f9f-402c-8626-5503068a0f93](https://github.com/Schwork-Corruption/corruptovania/assets/15365192/191725cc-e512-4742-93a5-e925fa1f4596)
  - The new randomized RM3E01.iso will be in the *MP3Randomizer\wbfs\Metroid Prime 3 - Corruption [RM3E01]* folder.

### Batch Scripts to Build an WBFS or CISO Image with SaveLocationPatcher
[UltiNaruto's batch scripts in #corruption-help](https://discord.com/channels/458432177223368704/772884568679383080/1124040094291083314) can be used in conjunction with [UltiNaruto/CorruptionSaveLocationPatcher](#Optional-Add-Ons) to conveniently patch the save slot location and create a WBFS or CISO (compressed ISO) image in one go.