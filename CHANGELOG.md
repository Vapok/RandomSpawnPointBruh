# 2.1.10 - Store Packaging & Dependency Alignment
* **Compatibility**: Updated internal dependencies and store build packaging.

<details>
<summary><b>2.0 Changelog History (Valheim Release)</b> (<i>click to expand</i>)</summary>



### 2.1.9 - Valheim 1.0.32 Update & Dependency Alignment
* **Compatibility**: Updated Jotunn to 2.30.3 and dependencies for Valheim 1.0.32 stability.

### 2.1.8 - Valheim 1.0.30 Update & Starting Kit Fix
* **Valheim 1.0.30 Support**: Fixed a spawn point search crash caused by a game engine update in Valheim 1.0.30.
* **Starting Kits**: Fixed an error when granting starting kit items on spawn.
* **Dependencies**: Updated dependencies for stability.
### 2.1.7 - Dedicated Server First-Spawn Login Fix
* **Dedicated Server Login Fix**: Fixed an issue where new characters joining a dedicated server for the first time (or respawning without a bed) would hang indefinitely on the loading screen after the intro cinematic.

### 2.1.6 - Valheim 1.0.21 Update & Starting Kit Fix
* **Starting Kits**: Fixed a rare error when granting biome starting kit items on spawn.
* **Documentation**: Added AI transparency audit disclosure to README.
* **Compatibility**: Updated dependencies for Valheim 1.0.21 and BepInEx 5.4.2360.




### 2.1.5 - Dependency Updates & Valheim 1.0.20 Alignment
* **Compatibility**: Updated internal dependencies for stability and Valheim 1.0.20 compatibility.

### 2.1.4 - Dependency Updates & Stability
* Updated internal dependencies for stability.

### 2.1.3 - Compatibility Stability
* **Compatibility Stability**: Updated dependencies for third party mod compatibilities.

### 2.1.2 - Dedicated Server Provisioning Stability
* **Dedicated Server Safety**: Ensured starter kit consumable ingestion is strictly bypassed on dedicated servers where local player profiles do not exist.
* **Dependency Updates**: Updated internal dependencies for stability.

### 2.1.1 - Configuration Sync & Stability Updates
* **Configuration Sync**: Resolved a library configuration synchronization issue.
* **Dependency Updates**: Updated internal dependencies for stability.

### 2.1.0 - Special POI Protection, Dynamic Biome Ranging & Biome Starting Kits
* **Biome Starting Kits**:
  * Added optional starter equipment packages tailored to your landing biome (Swamp, Mountains, Plains, Mistlands, Ashlands, Deep North, and Meadows) so you can survive dangerous biomes immediately.
  * Added options to use biome-specific starter kits or choose a single default starter kit across all spawns.
  * Automatically equips weapons and armor upon touchdown.
  * Automatically eats starter foods and drinks resistance meads upon landing so health, stamina, and environmental protections are active right away.
  * Optional Clean Slate setting to replace default rags and torch with your biome kit without interfering with items added by other mods.
  * Added `rspb_resetkit` devcommand (requires cheat mode enabled) to easily test or re-award starting kits in-game.
* **Special Trader Protection**: Added a configurable safety barrier and buffer distance around unique points of interest (Haldor, Hildir, and the Bog Witch) to prevent new random player spawns from triggering or prematurely revealing them on the map.
* **Ground Elevation & Water Safeguards**: Added a minimum altitude setting above sea level to guarantee players never spawn in water, soggy marshes, or shoreline surf.
* **Player & Base Separation**: Added configurable separation distance to prevent new spawns from landing inside or near active players, player bases, or wards.
* **Valkyrie Flight Minimap Guard**: Suppressed fog-of-war map exploration while riding the Valkyrie so flying into the world does not carve an explored trail across the map.
* **Dynamic Biome Ranging**: Spawn point searches now automatically use the natural distance bands of each selected biome (including full support for Deep North and Ashlands polar hemispheres), removing the need for manual range tuning.
* **Additional Biomes**: Added Ocean as a selectable biome.
* **Dedicated Server Compatibility**: Starting kit routines and client-side safe landing checks now cleanly bypass headless dedicated servers.
* **Dependency Updates**: Updated Jotunn to 2.30.2 and internal dependencies for stability.

### 2.0.7 - Dedicated Server Spawn Point Collision Fix
* **Dedicated Server Spawn Collision Fix**: Fixed an issue where multiple players connecting to a dedicated server would spawn on top of each other at identical coordinates.
* **Valheim 1.0.15 Alignment**: Updated game assembly references and internalized `Vapok.Valheim.Common` 3.13.1015.

### 2.0.6 - Splash Window Updates & Valheim 1.0.14 Alignment
* **Splash Window Updates**:
  * Telemetry is now unchecked when first loaded (Opt-In visibility)
  * Added Send Error Logs (Opt-Out)
  * Privacy Policy is now available directly in-game
  * Added Data Disclaimers on hover over checkboxes for transparency on what data is sent
* **Valheim 1.0.14 Alignment**: Updated game assembly references and internalized Vapok.Common 3.12.1014.


### 2.0.5 - Jewelcrafting Font Compatibility
* Fixed: Jewelcrafting packages it's own font which was overriding part of a vanilla font, causing the Splash screen to appear blank.
### 2.0.4 - Updated README with Telemetry Information
* Updated the README.md with Anonymous Telemetry information per request of mod stores.

### 2.0.3 - Unified Splash Screen & Telemetry Controls
* **Unified Startup Splash Screen**: Integrated with a centralized startup splash screen.
  * Added configurable `Show on Game Startup` which can be enabled or disabled in the configuration file.
* **Anonymous Telemetry**: 
  * Added configurable `Enable Anonymous Telemetry` configuration which can be enabled or disabled in the configuration file.
    * Defaults to enabled with auto-opt-in on launch. Uncheck to Opt-Out
    * ANONYMOUS DATA ONLY - I track version number and usage data. No personal data is ever collected. For more information, see the [Privacy Policy](https://vapok.io/privacy-policy/).

### 2.0.1 - Dependency & Compatibility Maintenance
* **Dependency Updates**: Updated Jotunn and BepInEx runtime package bindings.
* **Compatibility Maintenance**: Verified compatibility against the latest Valheim 1.0 release.
* **Documentation Improvements**: Standardized README, user guides, and technical patch documentation.

### 2.0.0 - Valheim 1.0 Release & Core Modernization
* Updated codebase and assembly references for Valheim 1.0.
* Rebuilt on .NET Framework 4.8 with updated Jotunn and Vapok.Valheim.Common shared libraries.
* Improved player spawn bounds safety and terrain collision detection.

</details>
