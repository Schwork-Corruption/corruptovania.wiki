> [!Note] 
> Corruptovania, as of version 1.2.1c, now comes included with Gollop's patcher built in.  
> There is no longer any need to download the patcher seperately.  
>   
> For older Corruptovania releases that do require downloading the patcher seperately, see [the previous guide for old Versions of Corruptovania](https://github.com/Schwork-Corruption/corruptovania/wiki/Setup-Guide/42e93373a2f565b10793d1dfbc287f3d215fc24e)

Corruptovania can create and export randomized games for *Metroid Prime 3: Corruption*.

As Corruptovania is an unofficial fork of [Randovania](https://randovania.org/), do not expect official support for this.  
That said, you may ask for help with setting up or playing the Randomizer in [#corruption-help](https://discord.com/channels/458432177223368704/772884568679383080) in the [Metroid Prime Randomizer Discord server](https://discord.com/invite/WWGcay6).  

This guide assumes that you are using Windows 10 or later.      
The patcher is compatible with the standalone NTSC-U (R3ME01) and the PAL (R3MP01) versions of the game.  
It is not compatible with the *Metroid Prime: Trilogy* version of the game.

## Downloads and Installation 
Dump your ISO image of the *Metroid Prime 3: Corruption* from disc.  
You can follow [these instructions](<https://wii.guide/dump-games.html>) to obtain the game's ISO image using a Wii or Wii U.

Download and extract [the latest Corruptovania release](https://github.com/Schwork-Corruption/corruptovania/releases).

Download and extract [the latest release of Dolphin Emulator](https://dolphin-emu.org/download/#releases).
> [!WARNING]  
> Community members report that this Randomizer may be playable with [PrimeHack](https://forums.dolphin-emu.org/Thread-fork-primehack-fps-controls-and-more-for-metroid-prime).  
> However, you may encounter PrimeHack-specific issues while doing so. 

## Randomizing the Game
Launch Corruptovania and generate a seed for *Metroid Prime 3: Corruption*:  
`Games` tab → `Metroid Prime 3: Corruption` → `Play` → Select or make a new preset → `Generate`  
When the game finishes generating, the Game Details window should appear.

If you would like to configure cosmetics, click `Customize Cosmetic options`.

To export the game, click `Export Game`. Follow the prompts to export your randomized game.
- For *Input File (Vanilla Wii ISO)*, browse and select your dumped *Metroid Prime 3: Corruption* disc ISO.
- For *Output File*, browse and select a location to place the randomized game file.  
> [!Note] 
> ISO is currently the only supported format for exporting.   
> WBFS support is planned for the future. In the meantime, software like [Wii Backup Manager](https://wii.hacks.guide/wii-backups.html#using-wii-backup-manager) can convert your games to WBFS format.
 

Finally, open the exported ISO with Dolphin.  
  Enjoy!

## Optional Add-Ons
Additional patches and tools for Corruption Randomizer

| Addon | Description | Links |
|-------|-------------|-------|
| [**__MP3Update__**](https://github.com/MrMiguel211/MP3Update)<br> | Randomizer-related fixes and improvement patches for Corruption.<br>Lists of changes can be found on the [Releases page](https://github.com/MrMiguel211/MP3Update/releases).<br>To use with Corruptovania, see [Installation Notes](https://github.com/Schwork-Corruption/corruptovania/wiki/Setup-Guide/_edit#using-mp3update-with-corruptovania)| [Home](https://github.com/MrMiguel211/MP3Update)<br>[Download](https://github.com/MrMiguel211/MP3Update/releases)<br>[Installation Notes](https://github.com/Schwork-Corruption/corruptovania/wiki/Setup-Guide/_edit#using-mp3update-with-corruptovania)  |
| [**__MPItemTracker__**](https://github.com/UltiNaruto/MPItemTracker) | An automatic item tracker that can be used with Corruption Randomizer in Dolphin.<br>While Corruptovania has its own automatic item tracker, this tracker is displayed on-top of Dolphin rather than in a separate window. | [Home](https://github.com/UltiNaruto/MPItemTracker)<br>[Download](https://github.com/UltiNaruto/MPItemTracker/releases) | |
<!-- Removed until working again --
| [**__Corruption Save Location Patcher__**](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher)  | On its own, Corruption Randomizer uses the same save slots as the vanilla Corruption game. To have the randomized game save to its own seperate save slots, you can use this patcher.<br>Can be used in conjuction with [these batch scripts](#Batch-Scripts-to-Build-an-WBFS-or-CISO-Image-with-SaveLocationPatcher) to conveniently patch the save slot location and create a WBFS or CISO (compressed ISO) image in one go | [Home](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher)<br>[Download](https://github.com/UltiNaruto/CorruptionSaveLocationPatcher/releases) | -->

### Using MP3Update with Corruptovania
While Corruptovania does not automatically apply MP3Update patches when exporting, 
you can make a vanilla ISO that is pre-patched with MP3Update to use as an Input ISO for Corruptovania:

> [!Important]
> You will need to join the [Metroid Prime Randomizer Discord Server](https://discord.com/invite/WWGcay6) to certain download files.

Download [Gollop's MP3Randomizer.7z in #corruption-general](https://discord.com/channels/458432177223368704/758832290838216704/782198313263956029) and extract the files to a new folder named `MP3Randomizer`  
Download [CreatePatchedISO.bat in #corruption-general](https://discord.com/channels/458432177223368704/758832290838216704/1287983213410652240) and place `CreatePatchedISO.bat` into `MP3Randomizer` Folder  
Download [MP3Update](https://github.com/MrMiguel211/MP3Update/releases) and extract it's contents into the `MP3Randomizer` Folder  

Navigate to the `MP3Randomizer` folder  
With the files downloaded and extracted, the MP3Randomizer should contain the same files and folders as this screenshot:
![image](https://github.com/user-attachments/assets/9afb6107-94a6-412e-8cf1-c500cfd598d7)

Place your vanilla Corruption ISO in the `iso` folder, named as `mp3.iso`

Run `ExtractIso.bat`  

Run `MP3Update.bat`

Run `CreatePatchedISO.bat`

When this is finished, `mp3_patched.iso` should appear in the `iso` folder. This is the vanilla game patched with MP3Update.  
You may now use `mp3_patched.iso` as an Input File when exporting the game in Corruptovania.
