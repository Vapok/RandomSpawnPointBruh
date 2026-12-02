# 2.1.10 - Store Packaging & Dependency Alignment
* **Dual-Flavor Store Build Pipeline**:
  * Updated internalized dependency `Vapok.Valheim.Common` to `3.1032.2`.
  * Added MSBuild `StoreTarget=Hexium` configuration so Thunderstore `Release` builds link the clean public NuGet package while Hexium, Nexus Mods, and GitHub Releases link the guarded `Hexium` build.

# 2.1.9 - Valheim 1.0.32 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1032.1.
  * Updated `JotunnLib` to 2.30.3 and aligned game assembly references to Valheim 1.0.32.

# 2.1.8 - Valheim 1.0.30 Update & Starting Kit Fix
* **Valheim 1.0.30 `SoftReference<T>.name` Fix (`SpawnPointGenerator.cs`)**:
  * Fixed `MissingMethodException: Method not found: string SoftReferenceableAssets.SoftReference'1.get_Name()` in `SpawnPointGenerator.GetSpecialPois()` caused by Valheim 1.0.30 renaming `SoftReference<T>.Name` to lowercase `SoftReference<T>.name`.
  * Updated `GetSpecialPois()` to prefer `loc.m_location.m_prefabName` and fall back to `loc.m_location.m_prefab.name` when `m_prefab.IsValid` is true.
* **Starting Kit `m_dropPrefab` Assignment & Lookup Safety (`BiomeStartingKit.cs`)**:
  * Fixed `NullReferenceException` in `Inventory.GetItem(string, int, bool)` when `TryGiveKit` cloned an `ItemData` directly from an `ObjectDB` template prefab where `m_dropPrefab` was null.
  * Assigned `itemData.m_dropPrefab = prefab` upon cloning and replaced direct `Inventory.GetItem(..., isPrefabName: true)` calls with a null-safe `FindItemInInventory` helper checking `candidate.m_dropPrefab != null`.
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1030.1.
  * Aligned game assembly references to Valheim 1.0.30.

# 2.1.7 - Dedicated Server First-Spawn Login Fix
* **Dedicated Server Client Spawn Readiness & Special POI Sync (`SpawnPointGenerator.cs`)**:
  * Fixed an infinite loading screen stall when a remote client joins a dedicated or player-hosted server without an existing logout point or bed spawn (`Game.FindSpawnPoint` -> `SpawnPointGenerator.GetSpawnPoint`).
  * Root Cause: `ZoneSystem.instance.LocationsGenerated` (`m_locationsGenerated`) is a server-authoritative property populated only by `ZoneSystem.Load` or `ZoneSystem.GenerateLocations` on the server/solo host. Remote clients receive location icons via `ZoneSystem.RPC_LocationIcons` (`m_locationIcons`), leaving `ZoneSystem.instance.LocationsGenerated` permanently `false` on remote clients and causing `GetSpawnPoint` to return `false` every frame.
  * Resolution: Scoped the `!ZoneSystem.instance.LocationsGenerated` readiness gate strictly to `ZNet.instance.IsServer()`. On remote clients (`!ZNet.instance.IsServer()`), gated spawn readiness on `ZoneSystem.instance.GetLocationIcon(startLocation, out originalPosition)` returning `true` (confirming `RPC_LocationIcons` has arrived from the server).
  * Updated `SpawnPointGenerator.GetSpecialPois()` to query `ZoneSystem.instance.GetLocationIcons(...)` when running on a remote client (`!ZNet.instance.IsServer()`), ensuring Special POI safety barriers remain active on dedicated servers.

# 2.1.6 - Valheim 1.0.21 Update & Starting Kit Fix
* **BiomeStartingKit Hardening (`RANDOMSPAWNPOINTBRUH-1`)**:
  * Added null guards on `Enabled`, `KitItems`, `ItemDrop.m_itemData.m_shared`, `player.GetInventory()`, and `player.GetSEMan()` in `BiomeStartingKit.TryGiveKit`.
* **Dependency & Engine Alignment**:
  * Inherited `VapokModBase` to declare `[BepInIncompatibility("IAmOnTheInternetAndItIsScary.NoPopUpsInMyValheim")]`.
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1021.2.
  * Aligned game assembly references to Valheim 1.0.21 and BepInEx 5.4.2360.

# 2.1.5 - Dependency Updates & Valheim 1.0.20 Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1020.1.
  * Aligned game assembly references to Valheim 1.0.20.

# 2.1.4 - Dependency Updates & Stability
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1017.1.
  * Aligned game assembly references to Valheim 1.0.17.

# 2.1.3 - Compatibility Stability
* **Compatibility Stability**: Updated dependencies for third party mod compatibilities.

# 2.1.2 - Dedicated Server Provisioning Stability
* **Headless Consumption Guard (`BiomeStartingKit.cs`)**:
  * In `BiomeStartingKit.DeliverKitCoroutine`, added `!GUIManager.IsHeadless()` guard prior to invoking `player.ConsumeItem(item, true)`, preventing `NullReferenceException` in `Player.EatFood` on dedicated servers where `Game.instance.GetPlayerProfile()` is null (resolves Sentry issue [RANDOMSPAWNPOINTBRUH-1](https://vapok-gaming.sentry.io/issues/RANDOMSPAWNPOINTBRUH-1)).

# 2.1.1 - Configuration Sync & Stability Updates
* **Library Configuration Synchronization (`Vapok.Valheim.Common`)**:
  * Updated internalized `Vapok.Valheim.Common` to 3.21.1015.
  * Resolves dedicated server issue where admin-only synchronized configurations were stuck in `ReadOnly = true` mode, preventing authorized server admins from editing mod settings in `ConfigDrawers`.
  * Synchronizes admin status immediately upon receiving `ZNet.RPC_AdminList`.

# 2.1.0 - Special POI Protection, Dynamic Biome Ranging & Biome Starting Kits
* **Biome Starting Kits & Auto-Provisions**:
  * Implemented `BiomeStartingKit` configuration and `StartingKitManager` component to deliver customizable equipment kits based on touchdown biome (`Heightmap.Biome`).
  * Added server-synced settings under `[Starting Kits (Synced)]`: `Enable Starting Kits` (default false), `Clear Vanilla Starting Items` (default true), `Auto-Equip Gear` (default true), and `Auto-Consume Foods and Meads` (default true).
  * Implemented coroutine-managed touchdown evaluation in `StartingKitManager`: queued natively on character creation via `Humanoid.GiveDefaultItems` without touching player `m_customData`. Defers item grant and consumption until `!Game.instance.WaitingForRespawn()`, `!player.InIntro()`, `!Hud.instance.m_loadingScreen.gameObject.activeInHierarchy`, and character is grounded. Prevents premature consumption or status effect loss during intro skip respawn cycles, and inherently prevents re-awarding on subsequent deaths, respawns, or re-joins.
  * Added dedicated server and headless execution guards (`GUIManager.IsHeadless()`) to prevent UI, console commands, or coroutine execution on headless runtimes.
  * Added targeted Harmony prefix on `Humanoid.GiveDefaultItem` to suppress only vanilla default items (`ArmorRagsLegs`, `ArmorRagsChest`, `Torch`) on new player profiles, fully coexisting with other mods that hook or append default items.
  * Targeted item removal on landing cleans up vanilla rags/torch without clearing third-party mod inventory items.
  * Auto-consume dynamically detects all consumables (`m_itemType == Consumable`), drinking meads/potions and eating foods via vanilla `Player.ConsumeItem` upon touchdown.
* **Special POI Protection & Configurable Buffer**:
  * Implemented `SpecialPoiBufferDistance` setting (`50f` to `500f`, default `100f`, synced).
  * In `SpawnPointGenerator`, implemented `GetSpecialPois()` and `IsNearSpecialPoi(...)` querying `ZoneSystem.instance.m_locationInstances` for locations where `m_location.m_iconPlaced == true` or `m_location.m_unique == true` (Haldor `Vendor_BlackForest`, Hildir `Hildir_camp`, Bog Witch `BogWitch_Camp`).
  * Enforced an exclusion barrier: $\text{Barrier} = \text{Base POI Reveal Radius } (500\text{m}) + \text{Valkyrie Flight Radius } (500\text{m}) + \text{SpecialPoiBufferDistance}$.
  * Guarded against premature evaluation during world generation by verifying `ZoneSystem.instance.LocationsGenerated` before generating candidate points and caching discovered locations.
* **Valkyrie Flight Minimap Exploration Suppression**:
  * Added Harmony prefix patch on `Minimap.UpdateExplore` (`Patches/Minimap.cs`) to return `false` while `player.InIntro()` is active, preventing fog-of-war uncovering along the flight corridor until touchdown.
* **Dynamic Biome Distance Ranging & Mathematical Overhaul**:
  * Replaced legacy sequential search radius stepping with direct mathematical evaluation via `WorldGenerator.instance` (`GetBiome`, `GetBiomeArea`, `GetHeight`).
  * Added `GetBiomeRangeBounds` defining native biome radii bands across all biomes, with polar hemisphere angular clamping for Ashlands ($\sin < 0$) and Deep North ($\sin > 0$).
* **Terrain, Water & Elevation Verification**:
  * Added `MinAltitudeAboveWater` configuration setting to prevent waterline, surf, or marshland submergence.
  * Tightened `SolidHeightTolerance` to $1.5\text{m}$ to ensure solid surface alignment.
* **Player & Base Separation Safeguards**:
  * Added `PlayerSeparationDistance` configuration checking `EffectArea.Type.PlayerBase`, `PrivateArea.m_allAreas` (wards), and active players via `Player.GetAllPlayers()`.
* **Default & Biome-Specific Starting Kit Controls**:
  * Added `UseBiomeSpecificStartingKit` configuration setting to toggle between landing-biome kits and a global default kit.
  * Added `DefaultStarterKit` setting to designate the fallback or global starting loadout.
* **Dependency & Framework Updates**:
  * Updated internalized `Vapok.Valheim.Common` to 3.19.1015.
  * Updated `JotunnLib` dependency to 2.30.2.

# 2.0.7 - Dedicated Server Spawn Point Collision Fix
* **Deterministic Pseudo-Random Generation Fix**:
  * Resolved an issue where multiple players joining a dedicated server would spawn on top of each other at identical coordinates.
  * Root Cause: Valheim's world generation routines (`AltBiomeWorldData.GenerateAltBiomes()` and `WorldGenerator`) invoke `UnityEngine.Random.InitState(...)` with the world seed upon client connection and do not restore the previous RNG state. Because `SpawnPointGenerator` relied on `UnityEngine.Random`, all connecting clients shared the exact same initial RNG state, producing identical coordinate sequences across clients.
  * Resolution: Removed `using Random = UnityEngine.Random;` and migrated `SpawnPointGenerator.GetRandomPointInBiome` to a local `System.Random` instance seeded uniquely per call with `Guid.NewGuid().GetHashCode()`.
  * Implemented non-deterministic polar coordinate calculations with uniform area distribution ($\theta \in [0, 2\pi)$, $\text{mag} = \sqrt{u}$) ensuring distinct, non-colliding random spawn locations for every player.

# 2.0.6 - Splash Window Updates & Valheim 1.0.14 Alignment
* **Splash Window Updates**:
  * Updated telemetry default to unchecked on first launch (Opt-In).
  * Added Send Error Logs toggle (Opt-Out) to capture anonymous crash diagnostics and error reports.
  * Added in-game scrollable Privacy Policy overlay with responsive mouse wheel support.
  * Added interactive tooltip data disclaimers on checkbox hover.
* **Valheim 1.0.14 Alignment**:
  * Aligned publicized game assembly and UnityEngine references to Valheim 1.0.14.
  * Updated internalized Vapok.Common dependency to 3.12.1014.

# 2.0.5 - Jewelcrafting Font Compatibility
* **Compatibility Fix**: Fixed issue where Jewelcrafting packages its own font which was overriding part of a vanilla font, causing the Splash screen to appear blank.
* **Vapok.Common Dependency Bump**: Updated internalized dependency to `Vapok.Valheim.Common` 3.11.1012.

# 2.0.4 - Updated README with Telemetry Information
* **Documentation Update**: Updated the README.md with Anonymous Telemetry and Privacy section per request of mod stores.
* **Vapok.Common Dependency Bump**: Updated internalized dependency to `Vapok.Valheim.Common` 3.9.1012.

# 2.0.3 - Unified Splash Screen & Telemetry Controls
* **Unified Startup Splash Screen & Telemetry**:
  * Updated `Vapok.Valheim.Common` dependency reference to `v3.5.1012`.
  * Registered mod metadata with centralized `ModSplashManager`.
  * Added `ShowSplashOnStartup` and `Enable Anonymous Telemetry` configuration bindings to `ConfigRegistry`.

# 2.0.1 - Dependency & Compatibility Maintenance
* **Runtime & Dependency Updates**:
  * Synchronized package manifest and project references with Jotunn `2.30.0` and BepInEx `5.4.2350`.
  * Verified build pipeline and ILRepack bundling with `Vapok.Valheim.Common` `3.2.1012`.
* **Compatibility & Documentation**:
  * Validated spawn location selection hooks and dedicated server synchronization against current Valheim 1.0 builds.
  * Standardized mod documentation, changelog tiers, and release staging.

# 2.0.0 - Valheim 1.0 Release & Core Modernization
* **Valheim 1.0 Compatibility**:
  * Updated assembly references for Valheim 1.0 (`1.0.12`), BepInEx 5.4.2350, and Jotunn 2.30.0.
  * Rebuilt on .NET Framework 4.8.
  * Bundled `Vapok.Valheim.Common` 3.2.1012 via ILRepack.
* **Spawn Intercept Patches**:
  * Updated Harmony patches intercepting player world initialization and initial spawn point determination (`Player.SetCustomSpawnPoint`, `Game.FindSpawnPoint`).
  * Ensured safe coordinate bounds validation and heightmap terrain collision resolution to prevent players from spawning beneath terrain.
  * Synchronized spawn configuration rules via Jotunn ServerSync across dedicated servers.

# 1.0.0 - Initial Release of RandomSpawnPointBruh
* Initial release of configurable player spawn positioning mechanics.
* Added support for Random Spawn Radius, Static Vector3 Coordinates, and Vanilla spawn behavior.
* Implemented ServerSync enforcement for multiplayer dedicated servers.
