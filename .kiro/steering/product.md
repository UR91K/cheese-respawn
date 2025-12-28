# ProperSave - Product Overview

ProperSave is a BepInEx mod for Risk of Rain 2 that adds save/load functionality to the game.

## Core Features

- Automatic save at the start of each stage
- One save file per profile for singleplayer
- Save deleted on player death (permadeath preserved)
- Multiplayer support (host-only requirement)
- Separate save files per game mode (Classic, Eclipse, Simulacrum)
- Cloud storage support (Steam/Epic Games)
- Mod developer API for custom save data

## Key Behaviors

- Saves trigger on `RoR2.Stage.onStageStartGlobal`
- Load button appears in lobby when valid save exists for current players
- Content hash validation warns about mod mismatches between save and load
- Console command `ps_force_load` for debug loading

## Target Users

- Risk of Rain 2 players wanting persistent progress
- Mod developers needing save/load integration
