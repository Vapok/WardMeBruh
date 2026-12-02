# 1.0.7 - Store Packaging & Dependency Alignment
* **Dual-Flavor Store Build Pipeline**:
  * Updated internalized dependency `Vapok.Valheim.Common` to `3.1032.2`.
  * Added MSBuild `StoreTarget=Hexium` configuration so Thunderstore `Release` builds link the clean public NuGet package while Hexium, Nexus Mods, and GitHub Releases link the guarded `Hexium` build.

# 1.0.6 - Valheim 1.0.32 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1032.1.
  * Updated `JotunnLib` to 2.30.3 and aligned game assembly references to Valheim 1.0.32.

# 1.0.5 - Valheim 1.0.30 Update & Session Reload Fix
* **Runic Keystone One-Time Registration Guard (`Items/KeystoneItemFactory.cs`)**:
  * Unsubscribed `PrefabManager.OnVanillaPrefabsAvailable -= RegisterKeystoneItems` after initial registration and added idempotency guards (`_customKeystones.ContainsKey(rune)` and `PrefabManager.Instance.GetPrefab(prefabName) != null`) in `RegisterKeystone`.
  * Eliminates `Failed to clone prefab, name already exists: WMB_Keystone_*` and `CustomItem '' has no prefab` Jotunn errors when logging out to the main menu (`FejdStartup` scene reload).
* **ShieldGenerator Teardown Passthrough (`Patches/Patch_ShieldGenerator_OnDestroy.cs`)**:
  * Updated `Patch_ShieldGenerator_OnDestroy.Prefix` to return `true` for standard non-ward `ShieldGenerator` instances now that vanilla Valheim 1.0.30 natively guards `(bool)m_shieldDomeEffect` in `ShieldGenerator.OnDestroy`.
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1030.1.
  * Aligned game assembly references to Valheim 1.0.30.

# 1.0.4 - Attunement Lightning Fix & Valheim 1.0.21 Update
* **Attunement Ceremony Non-Destructive VFX (`UI/Tabs/TabAttunement.cs`)**:
  * In `TabAttunement.SpawnPrefab`, instantiated ceremony prefabs (`lightningAOE`, `sfx_staffthunderblood_thunder`, `sfx_staffthunderblood_cast`) while inactive and stripped `Aoe`, `Collider`, `TimedDestruction`, `ZSyncTransform`, and `ZNetView` components via `DestroyImmediate` before activation.
  * Prevents `lightningAOE` from dealing structural/lightning AoE damage to the ward, surrounding base pieces, players, and tamed creatures, and eliminates duplicate networked ZDO spawns across multiplayer peers.
* **Dependency & Engine Alignment**:
  * Inherited `VapokModBase` to declare `[BepInIncompatibility("IAmOnTheInternetAndItIsScary.NoPopUpsInMyValheim")]`.
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1021.2.
  * Aligned game assembly references to Valheim 1.0.21 and BepInEx 5.4.2360.

# 1.0.3 - API Patcher Resolution & Mod Interop
* **Internal API Patcher MethodDefinition Invariant (`APIManager/Patcher.cs`)**:
  * In `Patcher.FixupModuleReferences.VisitMethod`, added guard check `!(method is MethodDefinition)` alongside `!(method is MethodSpecification)`.
  * Prevents Mono.Cecil `InvalidCastException: Unable to cast object of type 'Mono.Cecil.TypeReference' to type 'Mono.Cecil.TypeDefinition'` when downstream mods embed and compile copies of WardMeBruh API stubs directly into their own assemblies.
  * Rebuilt and synchronized internalized `APIManager.dll` across `References/APIManager/` and project binaries.

# 1.0.2 - Localization Support & UI Fixes

### Localization & UI Architecture
* **Full 35-Language Localization (`Translations/*.json`)**:
  * Integrated comprehensive localization coverage across all 35 languages supported by Valheim.
  * Added tokens for attunement rank footer status (`$wmb_footer_attunement_label`, `$wmb_attunement_none`) and boss progression requirements (`$wmb_boss_defeated`, `$wmb_boss_defeat_req`).
* **Dynamic Re-Localization (`WardTextElement`, `WardUIFactory`)**:
  * Added localization key tracking (`localizationKey`, `toUpper`) and `UpdateLocalization()` to `WardTextElement`.
  * Updated `WardUIFactory.CreateCard`, `CreateSettingRow`, `CreateBadgeRow`, and `SetupButtonText` to register localization keys automatically.
  * Implemented `WardMainWindow.LocalizeHierarchy` and `UpdateTabButtonLabels` to re-evaluate and update all UI labels, card headers, and navigation tabs each time the Ward Hub is opened.
* **Role Migration & Display Fallbacks (`WardRoleManager`, `TabManagement`)**:
  * Extended ZDO role migration in `WardRoleManager.GetRoleDefinitions` to remap legacy literal strings (`Owner`, `Manager`, `Resident`) to their respective tokens (`$wmb_role_owner`, `$wmb_role_manager`, `$wmb_role_resident`).
  * Added fallback token resolution in `WardRoleManager.GetRoleDisplayName` and `TabManagement.BuildRoleList`.
* **Premature UI Instantiation Prevention**:
  * Replaced calls to `Instance != null && Instance.IsOpen` across patch hooks (`Patch_Menu`, `Patch_PlayerController`, `Patch_PlayerInput`, `Patch_Door`, `Patch_Container`, `Patch_TeleportWorld`, `Patch_PrivateArea`, `WardRegistryManager`) with `HasInstanceAndOpen` to prevent early instantiation during title screen ticks before game localization loads.

# 1.0.1 - Controller Improvements & Dependency Updates
* **Controller Navigation & UI Refinements**:
  * Refined management role readability, slider stepping, and modal escape navigation.
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1020.1.
  * Aligned game assembly references to Valheim 1.0.20.

# 1.0.0 - Initial Release

### Architecture & Core Systems
* **Centralized Ward Management (`WardRegistryManager`, `WardNetworkRouter`)**:
  * Tracks and categorizes active base wards, extensions, and sub-wards across client and server runtimes.
  * ZDO persistence utilizing dedicated network keys (`WardZdoKeys`) for ward type, parent hierarchy, active power, attunement rank, and role assignments.
  * Synchronized peer updates via `WMB_SyncWardsToPeer` and RPC routing with change-gated delta broadcasts.
* **Role-Based Access Control (`WardRoleManager`, `WardPermissionIds`, `WardRole`)**:
  * Multi-tiered hierarchy supporting Owner, Manager, Contributor, Resident, and Guest roles with custom naming and color assignments.
  * Granular permission gates governing structure placement, demolition, container access, door operation, portal traversal, and ward administration.
  * Direct integration with server administration where admins retain Owner privileges while honoring configured rank progression gates.
* **Multi-Ward Compounds & Nested Sub-Wards (`WardType`, `WardPlacementChoiceModal`)**:
  * Base Extensions: Linking secondary ward stones to parent bases to share power, upkeep, defenses, and access roles across expanded boundaries.
  * Nested Sub-Wards: Independent enclosures situated within parent base boundaries supporting private containers, restricted doors, and distinct permissions.
  * Real-time placement modal (`WardPlacementChoiceModal`) prompting builders to select between Base Extension and Sub-Ward modes upon placing new ward stones.
* **Automated Base Upkeep Engine (`WardUpkeepService`, `Patch_Fireplace`, `Patch_Smelter`, `Patch_WearNTear`)**:
  * Automated refueling of fireplaces, braziers, and hearths within ward boundaries from local container stockpiles.
  * Autonomous smelter, kiln, and blast furnace feeding honoring configured ore and fuel ratios.
  * Periodic structural maintenance repairing damaged building components above configurable durability thresholds.
  * Autonomous livestock feeding from nearby forage containers.
* **Defensive Shields & Environmental Mitigation (`WardDefenseService`, `Patch_ShieldDome`, `Patch_SpawnSystem`)**:
  * Multi-stage protective shields featuring projectile deflection, hostile entity knockback, and electrical shock retaliation.
  * Environmental weather roof shielding preventing rain decay, structural dampness, and exposure damage.
  * Water damage mitigation shielding submerged and coastal wooden structures from decay.
  * Natural creature spawner suppression blocking creature spawns, nests, skeleton piles, and raid events inside active ward boundaries.
* **Runic Attunement Progression System (`WardProgressionService`, `KeystoneItemFactory`, `FloatingRune`)**:
  * 8-tier progression unlocking defensive, upkeep, and administrative features through Elder Futhark keystones (Fehu through Hagalaz).
  * 3D physical runestone pedestals orbiting ward stones in the world with procedural antialiased emissive glyphs (`RuneTextureFactory`) and floating bob animations.
  * 8 craftable Runic Keystones spanning Meadows to Ashlands tiers with embedded status lore chapters (`SE_KeystoneLore`).
  * Backpack inventory integration (`ABAPI_Client`) detecting and consuming keystones directly from worn packs during attunement rituals.
* **Gamepad & Controller Navigation (`WardGamepadNavHelper`, `WardDialogGamepadController`)**:
  * Analog stick and D-pad directional navigation with debounced auto-scrolling (`EnsureVisible`) across all menus, toggles, sliders, and buttons.
  * Tab switching via bumper controls ([LB] / [RB]) and section jumping via trigger controls ([LT] / [RT]).
  * Contextual controller legends, button shortcuts ([Y] Attunement, [X] Other Wards, [R3] Font Size, [B] Close), and in-world interaction prompts ([A] / [LT + A]).
* **Public Developer API Surface (`WardMeBruhAPI`, `WardPermissionRegistry`)**:
  * External mod registration for custom permissions, clearance overrides, and custom role extensions.
  * Dynamic Markdown API reference documentation generation on compilation (`WardMeBruhAPI.md`).
