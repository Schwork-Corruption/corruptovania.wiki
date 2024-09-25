> [!Note] 
> Corruptovania, as of version 1.2.1c, now comes included with Gollop's patcher built in.  
> There is no longer any need to download the patcher seperately!  
>   
> For the older Corruptovania releases that do require downloading the patcher seperately, see [the previous guide for old Versions of Corruptovania](https://github.com/Schwork-Corruption/corruptovania/wiki/Setup-Guide/42e93373a2f565b10793d1dfbc287f3d215fc24e)

While Corruptovania can create randomized seeds for Metroid Prime 3: Corruption and comes included with Gollop's Patcher to patch the game.

As Corruptovania is an unofficial fork of Randovania, do not expect official support for this. That said, you may ask for help with setting up or playing the Randomizer in [#corruption-help](https://discord.com/channels/458432177223368704/772884568679383080) [(Server Invite Link)](https://discord.com/invite/WWGcay6).  


If you're looking for a video guide, see [Schwartz Ghandi's video](https://www.youtube.com/watch?v=BGKt6qHWGjA).  
(Do note that this video references the older versions of Randovania - you will want to follow this with Corruptovania instead of Randovania.)    
  
This guide assumes that you are using Windows 10 or later.    
This guide will be using the USA copy of the game (RM3E01).
(Note: The Trilogy version of Prime 3 will not work.)  

## First-Time Setup
These steps should only be needed to done once for the first-time setup:

### Downloads and Installation 
- Dump your ISO image of the Metroid Prime 3: Corruption from disc.  
You can follow [these instructions](<https://wii.guide/dump-games.html>) to obtain the game's ISO image using a Wii.

- Download and extract [the latest Corruptovania release](https://github.com/Schwork-Corruption/corruptovania/releases).

- Download and extract [the latest release of Dolphin Emulator](https://dolphin-emu.org/download/#releases).   
  > Community members report that [PrimeHack](https://forums.dolphin-emu.org/Thread-fork-primehack-fps-controls-and-more-for-metroid-prime) may also work, however, this has not been extensively tested. Use at your own risk.

## Randomizing the Game
These are the steps to actually randomize the game.
You'll need to do perform these steps each time to generate a new seed:

### Generating a Seed with Corruptovania
- Launch Corruptovania Dev and generate a seed for Metroid Prime 3: Corruption:  
`Games` tab → `Metroid Prime 3: Corruption` → `Play` → (Select or make a new preset) → `Generate`  
When the game finishes generating, the Game Details window should appear.

- If you would like to configure cosmetics, click `Customize Cosmetic options`.

- To export the game, click `Export Game`. Follow the prompts to export your randomized game.
  - For *Input File (Vanilla Wii ISO)*, browse and select your dumped Metroid Prime 3: Corruption disc ISO.
  - For *Output File*, browse and select a folder to save the randomized game to.  
  **Note** ISO is currently the only supported format for exporting.   
  WBFS support is planned for the future. In the meantime, use software like Wii Backup Manager to convert your games to WBFS.

Then, open the exported ISO with Dolphin.
Enjoy!

***

## Optional Add-Ons
Additional patches and tools for Corruption Randomizer

| Addon | Description | Links |
|-------|-------------|-------|
| [**__MP3Update__**](https://github.com/MrMiguel211/MP3Update)<br> | Randomizer-related fixes and improvement patches for Corruption.<br>Lists of changes can be found on the [Releases page](https://github.com/MrMiguel211/MP3Update/releases)<br>Because these patches are not built-in to Corruptovania, see [this message in #corruption-general](https://discord.com/channels/458432177223368704/758832290838216704/1287983213410652240) [(Server Invite Link)](https://discord.com/invite/WWGcay6) for use with Corruptovania.| [Home](https://github.com/MrMiguel211/MP3Update)<br>[Download](https://github.com/MrMiguel211/MP3Update/releases)<br>[Installation Notes](https://discord.com/channels/458432177223368704/758832290838216704/1287983213410652240) [(Server Invite Link)](https://discord.com/invite/WWGcay6)  |
| [**__MPItemTracker__**](https://github.com/UltiNaruto/MPItemTracker) | An automatic item tracker that can be used with Corruption Randomizer in Dolphin. | [Home](https://github.com/UltiNaruto/MPItemTracker)<br>[Download](https://github.com/UltiNaruto/MPItemTracker/releases) | |
<!-- Removed until working again --
| [**__Corruption Save Location Patcher__**](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher)  | On its own, Corruption Randomizer uses the same save slots as the vanilla Corruption game. To have the randomized game save to its own seperate save slots, you can use this patcher.<br>Can be used in conjuction with [these batch scripts](#Batch-Scripts-to-Build-an-WBFS-or-CISO-Image-with-SaveLocationPatcher) to conveniently patch the save slot location and create a WBFS or CISO (compressed ISO) image in one go | [Home](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher)<br>[Download](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher/releases) | -->
