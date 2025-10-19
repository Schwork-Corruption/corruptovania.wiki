> [!Note]   
> Older Corruptovania releases before 1.2.1c require downloading the patcher seperately. See the [previous version of this guide](https://github.com/Schwork-Corruption/corruptovania/wiki/Setup-Guide/42e93373a2f565b10793d1dfbc287f3d215fc24e) for more info.

# Setup Guide

Corruptovania can create and export randomized games for *Metroid Prime 3: Corruption* that is playable with [Dolphin Emulator](https://dolphin-emu.org/download/) or on a real Wii/Wii U with a [backup loader](https://wii.hacks.guide/wii-loaders).

As Corruptovania is an unofficial fork of [Randovania](https://randovania.org/), do not expect official support for this.  
That said, you may ask for help with setting up or playing the Randomizer in [#corruption-help](https://discord.com/channels/458432177223368704/772884568679383080) in the [Metroid Prime Randomizer Discord server](https://discord.com/invite/WWGcay6).  

This guide assumes that you are using Windows 10 or later.      
The randomizer is compatible with the standalone NTSC-U (R3ME01) and the PAL (R3MP01) versions of the game.  
It is not compatible with the *Metroid Prime: Trilogy* version of the game.

## Downloads and Installation 
Download and extract [the latest Corruptovania release](https://github.com/Schwork-Corruption/corruptovania/releases).

Dump your **ISO** image of the *Metroid Prime 3: Corruption* from disc.  
You can follow [these instructions](<https://wii.guide/dump-games.html>) to obtain the game's ISO image using a Wii or Wii U.  
See [Input Validation](https://github.com/Schwork-Corruption/corruptovania/wiki/Input-Validation) to check if the ISO image is correct and valid.

> [!Warning]
> NKit ISO is **not** supported and will not work.

## Randomizing the Game
Launch Corruptovania and generate a seed for *Metroid Prime 3: Corruption*:  
`Play a new solo game` in the Welcome tab → `Metroid Prime 3: Corruption` → `Play` → Select or make a new preset → `Generate`  
When the game finishes generating, the Game Details window should appear.

If you would like to configure cosmetics, click `Customize Cosmetic options`.

To export the game, click `Export Game`. Follow the prompts to export your randomized game.
- For Input File (Vanilla Wii ISO), browse and select your dumped *Metroid Prime 3: Corruption* disc ISO.
- For Output File, browse and select a location to place the randomized game file.  
  Exporting as WBFS is recommended if you plan to play this on a Wii/Wii U. See [Playing on a Real Wii or Wii U Console](#playing-on-a-real-wii-or-wii-u-console) for more information.

Finally, play the exported game in Dolphin or your console's backup loader.  
Enjoy!

> [!Warning]
> Corruption Randomizer uses the *same* save slots as the official vanilla game.  
> Take care when deleting or overwriting save data!

## Optional Add-Ons
### Additional patches and tools for Corruption Randomizer

| Addon | Description | Links |
|-------|-------------|-------|
| [**__MP3Update__**](https://github.com/MrMiguel211/MP3Update)<br> | **MP3Update is now included with Corruptovania!**<br>To apply it, enable it in your preset: `Game Modifications` → `Quality of Life` → `Enable MP3Update`<br><br>Randomizer-related fixes and improvement patches for Corruption, such as backing out of a flight destination, a menu HUD to prevent softlocks (Hold A, B, DPad-Down then Shake your Wii Remote and Nunchuk), allowing the peeks of some items via scanning certain objects, removing cutscenes, as well as various fixed crashes. Lists of individual changes can be found on the project's [Releases page](https://github.com/MrMiguel211/MP3Update/releases).| (Built into Corruptovania) |
| [**__MPItemTracker__**](https://github.com/UltiNaruto/MPItemTracker) | An automatic item tracker that can be used with Corruption Randomizer in Dolphin.<br>While Corruptovania has its own automatic item tracker, this tracker is displayed on-top of Dolphin rather than in a separate window. | [Home](https://github.com/UltiNaruto/MPItemTracker)<br>[Download](https://github.com/UltiNaruto/MPItemTracker/releases) |
| [**__Gyro Controller Profile for Dolphin__**](https://github.com/SpoinKoza/DolphinProfiles/blob/master/Windows/Wiimote/SDL%20(20941%2B)/Metroid%20Prime%203%20%26%20Trilogy%20-%20Gyro.ini) | A controller profile for Dolphin Emulator that uses controller motion gyro sensors to emulate the pointer controls needed by the game.<br>This was intended for a Switch Pro Controller, but can likely be used with a DualShock 4/DualSense controller with simple changes.<br>Place in (Dolphin Emulator User Folder)\Config\Profiles\Wiimote  | [Download](https://github.com/SpoinKoza/DolphinProfiles/blob/master/Windows/Wiimote/SDL%20(20941%2B)/Metroid%20Prime%203%20%26%20Trilogy%20-%20Gyro.ini) |

### Unsupported Tools

| Tool | Description |
|-------|-------------|
| [**__PrimeHack__**](https://forums.dolphin-emu.org/Thread-fork-primehack-fps-controls-and-more-for-metroid-prime)<br> | A fork of Dolphin Emulator that implements keyboard and mouse controls and dual-stick controller controls for the Metroid Prime games. <br> <br> **⚠️ WARNING** <br> - PrimeHack is not supported by Corruptovania. While Corruption Randomizer can be played with PrimeHack, you may be on your own if you encounter issues playing the randomizer with PrimeHack. <br> - The logic database is primarily intended for a real Wii/Wii U or an official release of Dolphin. Many tricks in the logic database may not be possible on PrimeHack.


## Playing on a Real Wii or Wii U Console
Exporting the randomized game as WBFS is recommended if you plan to play this on a Wii/Wii U.  

To play on a real Wii or Wii U console, you'll need to setup the Homebrew Channel, patched custom IOS, and a Wii backup loader.   
  * You can follow these steps at [Wii Hacks Guide](https://wii.hacks.guide/) to set up the Homebrew Chaannel and patched custom IOS.
  * Then see [Wii Backup Loaders | Wii Hacks Guide](https://wii.hacks.guide/wii-loaders.html) for information on using Wii Backup Loaders.

Wii backup loaders need the game to be placed in a [specific location](https://wii.hacks.guide/wii-loaders.html#game-directory-structure) on your portable drive.  
On Windows, the file path the NTSC-U version is  
```
X:\wbfs\Metroid Prime 3 - Corruption [RM3E01]\RM3E01.wbfs
```  
The file path for the PAL version is
```
X:\wbfs\Metroid Prime 3 - Corruption [R3MP01]\R3MP01.wbfs
```  
(Replace `X` with your portable drive's letter.)  
