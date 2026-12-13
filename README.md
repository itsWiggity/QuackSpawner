# [QuackSpawner]
Light utility for the game Quack Hunters on Steam.

## Features
* Weapon/Item spawner cycle with F1, spawn in hotbar with F2.
* NoClip toggle with F3. Up/Dn with Q & E or SPACE & LCNTRL, LSHFT for extra speed.
* Godmode toggle with F4. Host ONLY.. Can still take explosive damage (for now).
* Infinite ammo enable with F5. This needs to be pressed whenever you change weapons to re-enable.
* Clear area enable with F6. This is adjustable in the config for clear distance.
* Refresh with F7 to clear notifications of spawned items or god/noclip toggled.
* Weapon damage modifier. This works on stock weapons that are not upgraded. You can upgrade accuracy, but not damage. No toggle to enable/disable, this is all time.
* Host session kick/ban. This is session only atm, so it is not persistent. F9 cycles through the targets, F10 kicks them, F11 bans them from joining until you close the current session.

## Requirements & Compatibility
* **Game Version:** v0.9.584
* **Dependencies:** BepInEx
* **Conflicts:** None found

## Installation
1. Download the latest `.zip` release from the official BepInEx GIT repo at https://github.com/bepinex/bepinex. 
2. Navigate to game install path. In Steam library right click the game, hover over manage, then click browse local files.  
3. Drag all files from the GIT release into the games install path.
4. Run Quack Hunters. At the main screen quit. This populates folders needed to proceed.
5. Download the latest QuackSpawner.dll and you.quackhunters.spawner.cfg from itsWiggity's GIT.
6. Place the QuackSpawner.dll into the plugins folder inside the BepInEx folder previously installed.
7. Run Quack Hunters to populate the rest of the folders needed for BepInEx.
8. Place the you.quackhunters.spawner.cfg into the config folder inside the BepInEx folder previously installed.
9. Launch the game.

## Credits & Permissions
* **Author:** itsWiggity
* **Permissions:** Free to use and redistribute.. 
