# ProperSave - Technical Stack

## Build System

- .NET SDK project (Microsoft.NET.Sdk)
- Target Framework: `netstandard2.1`
- NuGet for package management

## Core Dependencies

- BepInEx 5.4.19 (mod framework)
- Unity 2021.3.33 (game engine)
- RiskOfRain2.GameLibs 1.4.0 (game libraries)
- MMHOOK_RoR2 (runtime hooking)
- Zio (virtual filesystem abstraction)

## Optional Mod Support

- BiggerBazaar (`com.MagnusMagnuson.BiggerBazaar`)
- ShareSuite (`com.funkfrog_sipondo.sharesuite`)

## Serialization

- Custom JSON parser/writer in `PSTinyJson` namespace
- Uses `System.Runtime.Serialization` attributes (`[DataMember]`, `[IgnoreDataMember]`)
- Short property names via `[DataMember(Name = "x")]` to minimize save file size

## Hooking Patterns

- MonoMod IL hooks for method injection
- On hooks for method replacement
- HookEndpointManager for dynamic hook registration

## Localization

- JSON-based language files in `Language/{locale}/tokens.json`
- Supported: en, fr, ja, ru, uk, zh-CN
- T4 template generates `LanguageConsts.cs` from token keys

## Build Commands

```powershell
# Build the project
dotnet build ProperSave/ProperSave.csproj

# Build release
dotnet build ProperSave/ProperSave.csproj -c Release
```

## Distribution

- Thunderstore package manager
- Config in `thunderstore.toml`
- Version auto-synced from assembly version after build
