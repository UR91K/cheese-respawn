# Design Document: Respawn Button Feature

## Overview

The respawn button feature modifies the save/load lifecycle to preserve save files on death and adds a UI button to the death screen that allows players to reload the last stage save. This requires changes to three main areas:

1. **Save Deletion Logic**: Modify `Saving.cs` to conditionally preserve saves on death
2. **Death Screen UI**: Add a respawn button component to the game end panel
3. **Respawn Loading**: Implement the respawn flow that ends the current run and loads the saved state

The implementation follows the existing ProperSave patterns: MonoMod IL/On hooks for game logic, component-based UI integration, and coroutine-based async operations.

## Architecture

### Component Interaction Flow

```
Game End (Loss)
    ↓
[Modified] RunOnServerGameOver Hook
    ├─ Check: Is this a loss? (not win, not Eclipse/Weekly)
    ├─ YES → Preserve save file and metadata
    └─ NO → Delete save file (existing behavior)
    ↓
GameEndReportPanelController.Awake Hook
    ↓
RespawnButtonController Component Added
    ├─ Clones continue button
    ├─ Sets visibility based on conditions
    └─ Registers click handler
    ↓
Player Clicks Respawn Button
    ↓
Respawn Flow
    ├─ Set SuppressSaveFileDeletion flag
    ├─ End current run
    ├─ Wait for lobby load
    ├─ Wait for players ready
    ├─ Load saved game state
    └─ Clear suppression flag
```

## Components and Interfaces

### 1. Modified Saving Logic

**File**: `ProperSave/Saving.cs`

**Changes to `RunOnServerGameOver` method**:
- Add check for game ending type (win vs loss)
- Add check for run type (Eclipse, Weekly, etc.)
- Only delete save file if conditions indicate permadeath should apply
- Preserve save file and metadata for loss conditions

**New static flag**: `SuppressSaveFileDeletion`
- Used to prevent save deletion during respawn flow
- Set before ending run, cleared after lobby loads

### 2. Respawn Button Controller Component

**File**: `ProperSave/Components/RespawnButtonController.cs` (new file)

**Responsibilities**:
- Hook into `GameEndReportPanelController.Awake`
- Create and configure respawn button UI
- Handle respawn button click events
- Manage respawn flow (end run, load save)

**Key Methods**:
- `Awake()`: Store reference to GameEndReportPanelController
- `OnSetDisplayData(DisplayData)`: Called when death screen displays, controls button visibility
- `IsVisible` property: Getter/setter for button visibility
- `OnRespawnClicked()`: Handles respawn button click

**Visibility Rules**:
- Only show if: server/host AND loss AND not Eclipse/Weekly AND valid save exists
- Disable button if: no valid save file exists

### 3. Respawn Flow Implementation

**Location**: `RespawnButtonController.OnRespawnClicked()` method

**Flow**:
1. Validate run exists
2. Store current scene for validation
3. Set `Saving.SuppressSaveFileDeletion = true`
4. Store post-run destination override (for Eclipse/Weekly handling)
5. Call `NetworkSession.instance.EndRun()`
6. Wait for lobby scene to load
7. Wait for all players to be ready
8. Call `Loading.LoadLobby()`
9. Clear suppression flag

**Coroutine Pattern**:
- Use `RoR2Application.instance.StartCoroutine()` for async operations
- Implement nested coroutines for sequential waits
- Use `WaitUntil` for scene transitions and player readiness

## Data Models

### SaveFile (existing, no changes)

The `SaveFile` class already contains all necessary data. No modifications needed.

### SaveFileMetadata (existing, modified behavior)

**Existing behavior**: Metadata removed on game over
**New behavior**: Metadata preserved on loss, removed on win/Eclipse/Weekly

## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Save Preservation on Loss

*For any* run that ends in a loss (not a win), the save file and its metadata SHALL be preserved in the file system.

**Validates: Requirements 1.1, 1.2**

### Property 2: Save Deletion on Win

*For any* run that ends in a win, the save file and its metadata SHALL be deleted from the file system.

**Validates: Requirements 1.2**

### Property 3: Save Deletion on Eclipse/Weekly

*For any* run in Eclipse or Weekly mode that ends, the save file and its metadata SHALL be deleted regardless of win/loss status.

**Validates: Requirements 1.2, 1.3**

### Property 4: Respawn Button Visibility

*For any* death screen display, the respawn button SHALL be visible if and only if:
- The player is the server/host
- The run ended in a loss
- The run is not Eclipse or Weekly mode
- A valid save file exists for the current players

**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

### Property 5: Respawn Button Interactability

*For any* respawn button that is visible, the button SHALL be interactable if and only if a valid save file exists for the current players.

**Validates: Requirements 2.5, 2.6**

### Property 6: Respawn Loads Correct Save

*For any* respawn action triggered by clicking the respawn button, the system SHALL load the save file that was active before the run ended.

**Validates: Requirements 3.1, 3.2**

### Property 7: Respawn Suppresses Save Deletion

*For any* respawn action, the normal save file deletion that occurs on run end SHALL be suppressed, allowing the save to persist.

**Validates: Requirements 3.3**

### Property 8: Respawn Transitions to Lobby

*For any* respawn action, the system SHALL end the current run and transition to the lobby scene before loading the save.

**Validates: Requirements 3.4, 3.5, 3.6**

### Property 9: Multiplayer Respawn Restriction

*For any* multiplayer session where the player is not the server, clicking the respawn button SHALL have no effect.

**Validates: Requirements 5.1, 5.4**

### Property 10: Multiplayer Player Readiness

*For any* respawn action in multiplayer, the system SHALL wait for all participating network users to be ready before loading the save.

**Validates: Requirements 5.2, 5.3**

## Error Handling

### Save File Not Found

**Scenario**: Respawn button is clicked but the save file no longer exists

**Handling**:
- Button should be disabled if save doesn't exist (caught at visibility check)
- If file is deleted between visibility check and click, `Loading.LoadLobby()` will log error and abort gracefully
- No crash or exception propagation

### Scene Transition Failure

**Scenario**: Lobby scene fails to load after ending run

**Handling**:
- Coroutine checks if scene changed to unexpected location
- Logs warning and aborts respawn flow
- Suppression flag is cleared in finally block

### Network User Not Ready

**Scenario**: Players don't become ready within reasonable time

**Handling**:
- `WaitUntil` will timeout after default timeout period
- Respawn flow continues (may fail at load stage)
- Existing error handling in `Loading.LoadLobby()` handles missing users

### Eclipse/Weekly Mode Detection

**Scenario**: Run type changes or is not properly detected

**Handling**:
- Check both `Run.instance` type and scene type
- Fallback to conservative approach (don't show button if uncertain)
- Log warnings for unexpected states

## Testing Strategy

### Unit Tests

Unit tests verify specific examples and edge cases:

1. **Save Deletion Logic**
   - Test that save is deleted on win
   - Test that save is preserved on loss
   - Test that save is deleted on Eclipse mode
   - Test that save is deleted on Weekly mode
   - Test that metadata is correctly updated

2. **Button Visibility**
   - Test button is visible when all conditions met
   - Test button is hidden when not server
   - Test button is hidden on win
   - Test button is hidden on Eclipse/Weekly
   - Test button is disabled when no save exists

3. **Respawn Flow**
   - Test respawn sets suppression flag
   - Test respawn clears suppression flag
   - Test respawn transitions to lobby
   - Test respawn loads correct save file

4. **Multiplayer Scenarios**
   - Test client cannot trigger respawn
   - Test host can trigger respawn
   - Test respawn waits for player readiness

### Property-Based Tests

Property-based tests verify universal properties across many generated inputs:

1. **Property 1: Save Preservation on Loss**
   - Generate random runs with loss ending
   - Verify save file exists after run ends
   - Verify metadata is preserved

2. **Property 2: Save Deletion on Win**
   - Generate random runs with win ending
   - Verify save file is deleted after run ends
   - Verify metadata is removed

3. **Property 3: Save Deletion on Eclipse/Weekly**
   - Generate Eclipse/Weekly runs with various endings
   - Verify save file is deleted regardless of ending type
   - Verify metadata is removed

4. **Property 4: Respawn Button Visibility**
   - Generate various game states and run types
   - Verify button visibility matches expected conditions
   - Verify button state is consistent with save file existence

5. **Property 5: Respawn Button Interactability**
   - Generate various save file states
   - Verify button interactability matches save existence
   - Verify disabled button cannot be clicked

6. **Property 6: Respawn Loads Correct Save**
   - Generate random save states
   - Trigger respawn
   - Verify loaded state matches saved state

7. **Property 7: Respawn Suppresses Save Deletion**
   - Generate respawn scenarios
   - Verify save file persists after respawn flow
   - Verify suppression flag prevents deletion

8. **Property 8: Respawn Transitions to Lobby**
   - Generate respawn scenarios
   - Verify scene transitions to lobby
   - Verify run is ended before loading

9. **Property 9: Multiplayer Respawn Restriction**
   - Generate multiplayer scenarios with various player roles
   - Verify only server can trigger respawn
   - Verify clients cannot initiate respawn

10. **Property 10: Multiplayer Player Readiness**
    - Generate multiplayer respawn scenarios
    - Verify system waits for all players ready
    - Verify save loads only after readiness confirmed

### Test Configuration

- Minimum 100 iterations per property test
- Each property test tagged with feature name and property number
- Tag format: `Feature: respawn-button, Property {N}: {property_text}`
- Both unit and property tests required for comprehensive coverage
