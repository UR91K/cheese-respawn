# Implementation Plan: Respawn Button Feature

## Overview

This implementation plan breaks down the respawn button feature into discrete coding tasks. The feature requires modifications to the save deletion logic, creation of a new respawn button UI component, and implementation of the respawn flow. Tasks are ordered to build incrementally, with testing integrated throughout.

## Tasks

- [ ] 1. Modify save deletion logic to preserve saves on loss
  - Update `Saving.cs` to add `SuppressSaveFileDeletion` static flag
  - Modify `RunOnServerGameOver` hook to check game ending type
  - Add logic to preserve save file and metadata for loss conditions
  - Add logic to delete save file for win/Eclipse/Weekly conditions
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 6.2, 6.3_

- [ ]* 1.1 Write property tests for save preservation logic
  - **Property 1: Save Preservation on Loss**
  - **Property 2: Save Deletion on Win**
  - **Property 3: Save Deletion on Eclipse/Weekly**
  - **Validates: Requirements 1.1, 1.2, 1.3**

- [ ] 2. Create RespawnButtonController component
  - Create new file `ProperSave/Components/RespawnButtonController.cs`
  - Implement `Awake()` method to store GameEndReportPanelController reference
  - Implement `IsVisible` property with getter/setter for button visibility
  - Implement button cloning logic (clone continue button, position, configure)
  - Implement `OnSetDisplayData()` method to control visibility based on game state
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [ ]* 2.1 Write unit tests for RespawnButtonController UI creation
  - Test button is cloned from continue button
  - Test button is positioned correctly
  - Test button label uses correct language token
  - Test glyph icon is hidden
  - Test click listeners are properly configured
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [ ] 3. Implement respawn button visibility logic
  - Add method to check if respawn button should be visible
  - Check: is server/host (NetworkServer.active)
  - Check: run ended in loss (not win, not Eclipse/Weekly)
  - Check: valid save file exists for current players
  - Update `IsVisible` property to use these checks
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

- [ ]* 3.1 Write property tests for button visibility
  - **Property 4: Respawn Button Visibility**
  - **Property 5: Respawn Button Interactability**
  - **Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5, 2.6**

- [ ] 4. Implement respawn button click handler
  - Implement `OnRespawnClicked()` method
  - Validate run exists
  - Store current scene for validation
  - Set `Saving.SuppressSaveFileDeletion = true`
  - Store post-run destination override (for Eclipse/Weekly handling)
  - Call `NetworkSession.instance.EndRun()`
  - _Requirements: 3.3, 3.4_

- [ ] 5. Implement respawn flow coroutines
  - Create coroutine to wait for lobby scene load
  - Create coroutine to wait for all players ready
  - Create coroutine to load save after lobby ready
  - Chain coroutines together in proper order
  - Ensure suppression flag is cleared in finally block
  - _Requirements: 3.4, 3.5, 3.6_

- [ ]* 5.1 Write property tests for respawn flow
  - **Property 6: Respawn Loads Correct Save**
  - **Property 7: Respawn Suppresses Save Deletion**
  - **Property 8: Respawn Transitions to Lobby**
  - **Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5, 3.6**

- [ ] 6. Register RespawnButtonController hooks in plugin
  - Add hook registration in `ProperSavePlugin.Start()` method
  - Hook into `GameEndReportPanelController.Awake`
  - Add component to game end panel
  - Add hook unregistration in `ProperSavePlugin.Destroy()` method
  - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ] 7. Implement multiplayer respawn restrictions
  - Add check in `OnRespawnClicked()` to verify server status
  - Prevent client-side respawn attempts
  - Add check in visibility logic for multiplayer scenarios
  - _Requirements: 5.1, 5.4_

- [ ]* 7.1 Write property tests for multiplayer restrictions
  - **Property 9: Multiplayer Respawn Restriction**
  - **Validates: Requirements 5.1, 5.4**

- [ ] 8. Implement multiplayer player readiness synchronization
  - Add `WaitUntil(NetworkUser.AllParticipatingNetworkUsersReady)` in respawn flow
  - Ensure all players are ready before loading save
  - Handle timeout scenarios gracefully
  - _Requirements: 5.2, 5.3_

- [ ]* 8.1 Write property tests for multiplayer synchronization
  - **Property 10: Multiplayer Player Readiness**
  - **Validates: Requirements 5.2, 5.3**

- [ ] 9. Implement save file metadata preservation
  - Ensure metadata is preserved when save file is preserved
  - Ensure metadata is removed when save file is deleted
  - Verify metadata is used correctly in respawn flow
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [ ]* 9.1 Write property tests for metadata preservation
  - **Property 1: Save Preservation on Loss** (includes metadata)
  - **Property 2: Save Deletion on Win** (includes metadata)
  - **Property 3: Save Deletion on Eclipse/Weekly** (includes metadata)
  - **Validates: Requirements 6.1, 6.2, 6.3, 6.4**

- [ ] 10. Add language token for respawn button label
  - Add token "GAME_REPORT_SCREEN_RESPAWN_BUTTON_LABEL" to all language files
  - Add token to `LanguageConsts.cs` (or regenerate from T4 template)
  - Verify token is used in RespawnButtonController
  - _Requirements: 4.3_

- [ ] 11. Checkpoint - Ensure all tests pass
  - Run all unit tests and verify they pass
  - Run all property-based tests with minimum 100 iterations
  - Verify no regressions in existing functionality
  - Ask the user if questions arise

- [ ]* 12. Write integration tests
  - Test full respawn flow from death screen to loaded save
  - Test respawn in singleplayer scenarios
  - Test respawn in multiplayer scenarios
  - Test respawn with various run types and endings
  - _Requirements: 1.1, 1.2, 1.3, 2.1, 2.2, 2.3, 2.4, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 5.1, 5.2, 5.3, 5.4_

- [ ] 13. Final checkpoint - Ensure all tests pass
  - Run all unit tests and verify they pass
  - Run all property-based tests with minimum 100 iterations
  - Run integration tests
  - Verify no regressions in existing functionality
  - Ask the user if questions arise

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties
- Unit tests validate specific examples and edge cases
- The implementation follows existing ProperSave patterns using MonoMod hooks and component-based UI
