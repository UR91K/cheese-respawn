# ProperSave - Project Structure

```
ProperSave/
├── ProperSave.csproj          # Project file
├── ProperSavePlugin.cs        # Main plugin entry point (BepInPlugin)
├── Saving.cs                  # Save logic and hooks
├── Loading.cs                 # Load logic and hooks
├── SaveFile.cs                # Root save file structure
├── SaveFileMetadata.cs        # Save file metadata handling
├── LobbyUI.cs                 # UI integration for load button
├── ModSupport.cs              # Third-party mod compatibility
├── LostNetworkUser.cs         # Disconnected player handling
├── Extensions.cs              # Extension methods
│
├── Data/                      # Serializable data structures for game state
│   ├── CharacterMasterData.cs # Player/minion character data
│   ├── InventoryData.cs       # Item inventory
│   ├── EquipmentData.cs       # Equipment slots
│   ├── LoadoutData.cs         # Character loadouts
│   ├── RngData.cs             # RNG state preservation
│   └── ...                    # Other game state data
│
├── SaveData/                  # Higher-level save structures
│   ├── RunData.cs             # Run-level data
│   ├── PlayerData.cs          # Per-player data
│   ├── TeamData.cs            # Team state
│   ├── MinionData.cs          # Minion/drone data
│   ├── Artifacts/             # Artifact-specific save data
│   └── Runs/                  # Game mode specific data (Simulacrum)
│
├── Components/                # Unity MonoBehaviour components
│   └── ...                    # UI input handling
│
├── PSTinyJson/                # Custom JSON serialization library
│   ├── JSONParser.cs          # Deserialization
│   ├── JSONWriter.cs          # Serialization
│   └── DiscoverObjectTypeAttribute.cs
│
├── Language/                  # Localization files
│   └── {locale}/tokens.json
│
├── LanguageConsts.cs          # Generated language token constants
└── LanguageConsts.tt          # T4 template for LanguageConsts.cs

Libs/                          # External DLL references (not distributed)
```

## Key Patterns

- `Data/` classes: Low-level serializable structures with `[DataMember]` attributes
- `SaveData/` classes: Composite structures that aggregate Data classes
- Each data class has a constructor for saving and `LoadData()` method for restoring
- Plugin entry point registers hooks in `Start()`, unregisters in `Destroy()`
