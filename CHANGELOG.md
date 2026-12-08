# Changelog

## 1.4.0 - Update 8 Support - 2026-12-08

Supports Hytale 0.7 and Hytale 0.8 (Update 8). Requires Alec's Tamework `>=4.0.0 <7.0.0`: Tamework 5.x on Hytale 0.7, Tamework 6.x on Hytale 0.8. Hytale 0.5 and 0.6 are no longer supported.

## 1.3.1 - Hytale 0.7 Compatibility Hotfix - 2026-10-13

### Changed

- Expanded declared Hytale server compatibility to `>=0.5.0 <0.8.0`, allowing stable Hytale 0.7 while retaining the existing minimum version.

## 1.3.0 - Animal Husbandry Workbench and Tamework 5 - 2026-10-05

### Added
- The Nametag is crafted at the Animal Husbandry Workbench instead of the Farmer's Workbench when Alec's Animal Husbandry 4.0.0 or newer is installed. Without Animal Husbandry, the recipe stays at the Farmer's Workbench.

### Changed
- Widened the required Alec's Tamework dependency to `>=4.0.0 <6.0.0`, so Nametags loads with Tamework 5.

## 1.2.8 - Tamework 4 Compatibility and Translations - 2026-09-14

### Added
- Added German, Spanish, French, Canadian French, and Brazilian Portuguese translations for the Nametag item.

### Changed
- Updated the required Alec's Tamework dependency to `>=4.0.0 <5.0.0`. Install Tamework 4.0.0 or newer in the 4.x line before updating Nametags.

## 1.2.7 - Beacon telemetry descriptor migration - 2026-09-01

### Changed

- Moved the passive telemetry descriptor to Beacon's `Server/Beacon/project.json` contract.

## 1.2.6 - Stable 0.6 Compatibility Hotfix - 2026-08-27

### Changed
- Expanded declared Hytale Server compatibility to `>=0.5.0 <0.7.0`.

## 1.2.5 - Tamework 3 Compatibility and Nametag Updates - 2026-08-11
### Added
- Added Modifold as a release destination.

### Changed
- Updated the Alec's Tamework! dependency to version 3.
- Changed the Nametag item quality to Uncommon.
- Updated project author and website links.

## 1.2.4 - Nametag Stack and Telemetry Updates - 2026-07-14

### Changed
- Moved the telemetry descriptor to `Server/Telemetry/project.json`, updated it to the current stats descriptor schema, and removed dev endpoint overrides so Alec's Telemetry uses its default hosted endpoint.
- Increased the nametag stack size from 1 to 100 and reduced the naming cooldown from 2 seconds to 0.5 seconds.
- Declared Hytale `0.5.x` compatibility; Modtale publishing targets concrete game version `0.5.3`.

## 1.2.3 - Telemetry Stats and Release Metadata - 2026-06-18

### Added
- Added a telemetry consent icon and stats descriptor so Alec's Nametags can opt into hosted usage summaries through the shared telemetry consent flow.

### Changed
- Updated release metadata for Hytale `0.5.x`, Modtale `0.5.3`, Alec's Tamework `2.15.x`, and manifest version `1.2.3`.

### Fixed
- Updated hosted telemetry stats routing to the current Alec telemetry ingest endpoint used by the shared rollout.

## 1.2.2 - Asset Pack Icon - 2026-06-07

### Added
- Added a 256x256 in-game icon for the Nametags asset pack.

## 1.2.1 - Update 5 Compatibility + Publishing Metadata - 2026-05-26

### Changed
- Updated release metadata for Hytale server `0.5.0`, Alec's Tamework `2.11.x`, and manifest version `1.2.1`.
- Updated CurseForge publishing to upload changelogs as HTML.
- Updated Modtale release metadata to target Hytale `0.5.0`.

## 1.2.0 - Random Name System Support - 2026-04-02
### Added
- Added `RandomNamesId: "TwNamesDefault"` to `NameItem_Alecs_Nametag`, enabling compatibility with Tamework's random-name system for naming flows.

### Changed
- Updated `manifest.json` version to `1.2.0`.
- Expanded `.gitignore` to ignore local IntelliJ project files under `.idea/`.

## 1.1.4 - Release Metadata Cleanup + Compatibility Refresh - 2026-03-26
### Changed
- Updated `manifest.json` version to `1.1.4`.
- Updated release compatibility metadata to `ServerVersion`/`gameVersions` `2026.03.26-89796e57b`.
- Updated README badge link for Animal Husbandry to the current CurseForge URL.

### Fixed
- Removed unsupported Modtale dependency relation payload from `.release/publish-config.json` so release submissions do not include rejected dependency metadata.

## 1.1.3 - Release Alignment (Tamework 2.4) - 2026-03-15
### Added
- Added UpdateChecker support in `manifest.json`.

### Changed
- Updated `manifest.json` version to `1.1.3`.
- Updated dependency declaration to `Alechilles:Alec's Tamework! 2.4.x`.
- Normalized `manifest.json` `ServerVersion` to lowercase (`2026.02.19-1a311a592`) for consistency with the current release set.
- Updated README requirements to reflect Tamework `2.4.x`.

## 1.1.2 - Release Publish Hotfix - 2026-03-11
### Changed
- Updated `manifest.json` version to `1.1.2`.
- Updated release publish metadata config to stop submitting dependency relation payloads that are currently rejected by CurseForge.
- Restored release dependency metadata for publishing (`requiredProjects` with CurseForge slugs and `requiredModIds` for Modtale).
- Synced `publish-curseforge.ps1` with the shared dependency-aware release script used by the other Alec mods.

## 1.1.1 - Release Tooling + Config Fixes - 2026-03-11
### Added
- Added release automation scaffolding (`publish.yml`, release scripts, and `.release/publish-config.json`).
- Added `LICENSE.txt` to the repository.

### Changed
- Updated `manifest.json` version to `1.1.1`.
- Updated dependency declaration to `Alechilles:Alec's Tamework! 2.1.x` (replacing the old pinned split dependency wording).
- Added explicit `ConfigId: "NameItem_Alecs_Nametag"` on `Alecs_Nametag` interaction wiring to ensure the intended naming rules config is used.
- Updated README content and refreshed project shields/badges.
- Hardened publish automation with dependency metadata support for CurseForge/Modtale and stricter upload failure handling.
- Updated Modtale release config to lowercase game version identifier format.
- Updated packaging config to exclude the empty `Common` folder from Nametags release artifacts.

## 1.1.0 - 2026-02-24
### Changed
- Updated dependencies to `Alec's Tamework!` and `Alec's Tamework! (Assets)` version `2.1.x`.
- Updated `ServerVersion` compatibility to `2026.02.19-1A311A592`.
- Added repository documentation (`README.md` and `CHANGELOG.md`).

## 1.0.0 - 2026-02-17
### Added
- Initial release of Alec's Nametags.
- Added craftable `Alecs_Nametag` item.
- Added Tamework naming config (`NameItem_Alecs_Nametag`) and English localization.
