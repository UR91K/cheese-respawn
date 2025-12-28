# Requirements Document: Respawn Button Feature

## Introduction

This feature adds a respawn button to the death screen that allows players to reload the last save made at the beginning of the current stage, instead of immediately deleting the save file on death. This preserves the permadeath mechanic while allowing players to retry a stage they failed.

## Glossary

- **Save File**: A persistent JSON file containing the complete game state at a specific point in time
- **Stage**: A level/scene in Risk of Rain 2 where gameplay occurs
- **Death Screen**: The game end report panel shown when the run ends in a loss
- **Respawn**: Reloading the last saved game state and returning to the stage where the save was made
- **Permadeath**: The game mechanic where player progress is lost on death
- **Stage Save**: A save file created at the beginning of each stage (not on death)
- **Game End Panel**: The UI panel displayed when a run ends (win or loss)
- **Network Server**: The host/server in multiplayer mode

## Requirements

### Requirement 1: Preserve Save Files on Death

**User Story:** As a player, I want my save file to persist when my run ends, so that I can retry the stage I failed.

#### Acceptance Criteria

1. WHEN a run ends in a loss, THE System SHALL NOT delete the save file
2. WHEN a run ends in a win, THE System SHALL delete the save file (permadeath preserved)
3. WHEN a run ends in Eclipse or Weekly mode, THE System SHALL delete the save file (these modes disconnect immediately)
4. WHEN a player quits during a run, THE System SHALL preserve the save file for later loading

### Requirement 2: Display Respawn Button on Death Screen

**User Story:** As a player, I want to see a respawn button on the death screen, so that I can easily reload my last save.

#### Acceptance Criteria

1. WHEN the death screen is displayed after a loss, THE System SHALL show a respawn button
2. WHEN the death screen is displayed after a win, THE System SHALL NOT show a respawn button
3. WHEN the death screen is displayed in Eclipse or Weekly mode, THE System SHALL NOT show a respawn button
4. WHEN the death screen is displayed in multiplayer and the player is not the server, THE System SHALL NOT show a respawn button
5. WHEN a valid save file exists for the current players, THE System SHALL make the respawn button interactable
6. WHEN no valid save file exists for the current players, THE System SHALL disable the respawn button

### Requirement 3: Load Save on Respawn Button Click

**User Story:** As a player, I want clicking the respawn button to reload my last save, so that I can retry the stage.

#### Acceptance Criteria

1. WHEN the respawn button is clicked, THE System SHALL load the last saved game state
2. WHEN the respawn button is clicked, THE System SHALL return the player to the stage where the save was made
3. WHEN the respawn button is clicked, THE System SHALL suppress the normal save file deletion that occurs on run end
4. WHEN the respawn button is clicked, THE System SHALL end the current run and transition to the lobby
5. WHEN the respawn button is clicked, THE System SHALL wait for all players to be ready before loading the save
6. WHEN the respawn button is clicked, THE System SHALL load the save after the lobby is fully loaded

### Requirement 4: Respawn Button UI Integration

**User Story:** As a player, I want the respawn button to look and feel consistent with the game's UI, so that it integrates seamlessly.

#### Acceptance Criteria

1. WHEN the respawn button is created, THE System SHALL clone the existing continue button from the death screen
2. WHEN the respawn button is created, THE System SHALL position it after the continue button
3. WHEN the respawn button is created, THE System SHALL set its label text to use the token "GAME_REPORT_SCREEN_RESPAWN_BUTTON_LABEL"
4. WHEN the respawn button is created, THE System SHALL hide the glyph icon
5. WHEN the respawn button is created, THE System SHALL remove all existing click listeners before adding the respawn handler

### Requirement 5: Multiplayer Respawn Support

**User Story:** As a multiplayer host, I want respawn functionality to work in multiplayer mode, so that my group can retry stages together.

#### Acceptance Criteria

1. WHEN respawn is triggered in multiplayer, THE System SHALL only allow the server/host to initiate the respawn
2. WHEN respawn is triggered in multiplayer, THE System SHALL wait for all participating network users to be ready
3. WHEN respawn is triggered in multiplayer, THE System SHALL load the save for all players simultaneously
4. WHEN a client attempts to respawn in multiplayer, THE System SHALL prevent the action

### Requirement 6: Save File Metadata Preservation

**User Story:** As the system, I want to maintain save file metadata correctly, so that saves can be properly identified and loaded.

#### Acceptance Criteria

1. WHEN a save file is created at stage start, THE System SHALL store its metadata
2. WHEN a run ends in a loss, THE System SHALL preserve the save file metadata
3. WHEN a run ends in a win, THE System SHALL remove the save file metadata
4. WHEN respawn is triggered, THE System SHALL use the preserved metadata to locate and load the correct save file
