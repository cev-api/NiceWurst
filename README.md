# 🌸 NiceWurst Build Guide

 ![Nice](https://i.imgur.com/Yd5er9y.png)

![ClickGUI](https://i.imgur.com/DhhqLX9.png)

**NiceWurst** is a *cheat-free, survival-friendly* variant of the [Wurst7-CevAPI](https://github.com/cev-api/Wurst7-CevAPI) client.  
It’s designed for players who want Wurst 7 CevAPI’s quality-of-life and creative utilities — without unfair features.

You don’t need a separate repository or fork which is why this one is empty.
Just clone [Wurst7-CevAPI](https://github.com/cev-api/Wurst7-CevAPI)  and compile it with a single Gradle flag: `-Pnicewurst=1`.

This means as [Wurst7-CevAPI](https://github.com/cev-api/Wurst7-CevAPI) is updated, so is NiceWurst!

---

## Where Can I Download It?

I have pre-compiled releases within [Wurst7-CevAPI](https://github.com/cev-api/Wurst7-CevAPI/releases) but if you want the latest pre-releases you'll have to keep reading and compile it yourself!

### Modrinth

This mod has been approved for listing on [Modrinth](https://modrinth.com/mod/nicewurst) and will now be the primary source for all updated compiled releases.

---

## What Makes NiceWurst Different to Wurst 7 CevAPI?

**Config Separation**: The runtime folder is chosen with ```BuildConfig.NICE_WURST``` so config files go under ```.minecraft/nicewurst/```. This is to ensure the separation of [Wurst7-CevAPI](https://github.com/cev-api/Wurst7-CevAPI) configurations from NiceWurst.

**Whitelisting**: The allowed set is implemented in ```NiceWurstModule.java``` via ```ALLOWED_HACKS``` (only those hacks remain enabled/visible) and ```ALLOWED_NAME_ONLY``` (e.g. ClickGUI, Navigator). This means once the project is compiled all other hacks remain inaccessible permanently.

**Removing Sensitive Features**: Access to Alt Manager, Anti-Fingerprint, and the XRay blocks manager is controlled by ```NiceWurstModule.showAltManager()```, ```showAntiFingerprintControls()```, and ```showXrayBlocksManager()``` - they return false when NiceWurst is active (features remain in code but are disabled). These aren't needed, nor nice, so they are removed.

**Render / No Wall‑Peek**: Depth-testing and tracer visibility enforcement are implemented in ```NiceWurstModule.java``` (```enforceDepthTest```, ```enforceDepthTest(RenderType)```, ```shouldEnforceTracerVisibility()```, ```shouldRenderTarget()```), and are applied in render utilities so ESPs/tracers obey depth tests for most callers (exceptions and exact caller lists are enumerated in the module such as ```net.wurstclient.hacks.WaypointsHack```). _This means that all ESP rendering does **not** pass through walls_.

## White Listed/Allowed Features

These features are what remains of the original [Wurst7-CevAPI](https://github.com/cev-api/Wurst7-CevAPI) client and were selected and or modified for their utility and to ensure there is no unfair advantage.

### Blocks

* AutoBuild - Builds selected templates after a starter block is placed, with named templates and `.autobuild` command support.
* AutoSign - Automatically writes configured text to signs as they are placed or edited.
* AutoTool - Selects the fastest applicable tool and can use tools from the inventory when appropriate.
* AutoClicker - Performs configurable repeated clicks for selected block or interaction workflows.
* SpeedNuker - Breaks nearby blocks rapidly, with mining modes, tool switching, left-click activation, and tool-preservation controls.
* Nuker - Breaks nearby blocks according to configurable range, filters, and mining modes.
* AirPlace - Places blocks without requiring a directly clickable face.
* AutoFarm - Automatically farms configured crops and replants them when possible.
* AutoMine - Automatically mines selected blocks within range.
* BuildRandom - Places selected blocks with randomized placement for varied builds.
* BedBreakAura - Finds and breaks beds around the player.
* Excavator - Breaks blocks throughout a selected area while moving through it.
* HandNoClip - Interacts with blocks through obstructions and supports targeting boats through walls.
* InstantBunker - Builds a small defensive bunker around the player.
* MusicAura - Interacts with nearby note blocks and music-related blocks automatically.
* ScaffoldWalk - Places blocks beneath the player for safer bridging and walking.
* SilkOnly - Prevents configured blocks from being broken without Silk Touch.
* TargetPlace - Places blocks at the selected target with improved placement handling.
* TemplateTool - Creates and applies AutoBuild templates by scanning structures.
* SourceFill - Finds nearby water and lava sources, highlights them, and fills them with configured blocks.
* SuperInstaMine - Uses packet-based mining to break blocks quickly, with pattern, tool, direction, and rendering controls.
* FastFill - Fills every reachable position in a selected area with a chosen block, with range, speed, replace, air-place, and tool-switch controls.
* AutoSpawnProofer - Finds nearby spawnable blocks and can place configured light sources, with range, light-level, and ESP settings.
* AreaNuker - Breaks reachable blocks inside a selected box while moving through it.
* DuraSwap - Saves mining-tool durability by swapping to a suitable sacrificial item as blocks break while optionally preserving required drops and enchantment behavior.
* Tillaura - Automatically targets nearby entities for configured interactions.
* TreeBot - Automatically chops trees and handles the resulting drops.
* Tunneller - Mines tunnels through blocks according to configurable settings.
* VeinMiner - Mines connected groups of matching blocks.
* StairMaker - Builds a continuous diagonal staircase in front of the player, with smooth climbing and optional FastPlace support.

### Chat

* AutoChat - Provides configurable AI-assisted chat completion with editable prompts and model settings.
* ClientChatOverlay - Separates client messages from chat and supports routed messages, clickable components, wrapping, chat heads, server username colors, and PixelTwemoji emoji rendering.
* Mention - Plays a selected sound when the player’s name is mentioned.
* NoPlayerChat - Filters or silences player chat.
* ChatSpam - Repeats a configured message or sends messages line by line from a file.
* CommandSpam - Repeats a configured command or sends commands line by line from a file.
* PlayerMute - Mutes selected players and provides an in-game player list/editor.
* ChatTranslator - Translates chat messages using configurable settings.
* FancyChat - Adds configurable formatting and styling to chat.

### Movement

* BunnyHop - Jumps automatically to maintain movement momentum.
* AutoSprint - Keeps the player sprinting without holding the sprint key.
* AutoSwim - Automatically triggers swimming movement when appropriate.
* AutoWalk - Moves forward continuously without holding the movement key.
* AntiHunger - Reduces hunger loss during movement and actions.
* BedrockEscape - Finds safer routes through bedrock and assists with boat-based bedrock escape methods.
* Dolphin - Provides dolphin-like bobbing movement in water.
* EntityControl - Adds configurable control over rideable entities.
* InvWalk - Allows movement while inventories and other screens are open.
* PearlDrop - Drops ender pearls into suitable stasis-chamber locations.
* SafeWalk - Prevents accidentally walking off block edges.
* Sneak - Keeps the player sneaking automatically.
* FastLadder - Speeds up ladder and vine climbing.
* Fish - Provides configurable movement and control while in water.
* AntiGeyser - Cancels the upward relative motion from Potent Sulfur geysers and can hide their particles.
* ElytraBounce - Automates the timed jump/fall-flying sequence used for fast elytra highway travel.
* ElytraPitch - Provides configurable elytra pitch control for more precise flight movement without rockets.

### Combat

* AntiProjectile - Deflects incoming fireballs and shulker bullets with prediction, range, cooldown, and inventory controls.
* AttributeSwap - Swaps configured equipment or attributes for selected mechanics, with target-slot restrictions.
* AutoArmor - Automatically equips better armor from the inventory.
* AutoPotion - Automatically uses configured potions when needed.
* AutoLeave - Leaves the server when configured health or danger conditions are reached.
* AutoRespawn - Automatically respawns after death.
* AutoSoup - Automatically consumes mushroom stew when needed.
* AutoTotem - Moves Totems of Undying to the off-hand and can display totem-pop counts.
* PearlIntercept - Throws a pearl to match another player’s pearl location.
* ShieldSwing - Keeps a shield raised while allowing configured attacks.
* WindChargeKey - Provides key-driven wind-charge movement controls.

### Render

* BlockOverlay - Customizes block-selection and mining-progress overlays with independent colors, fill, opacity, pulse, glow, rainbow, and through-wall settings.
* BarrierESP - Highlights invisible barrier blocks.
* DamageESP - Shows floating damage numbers with configurable text, fade, opacity, and chat-summary options.
* DurabilityHUD - Displays armor and held-item durability, including optional enchantment colors.
* ElytraInfo - Shows flight-related Elytra information and durability.
* Freecam - Moves the camera independently of the player.
* Fullbright - Increases client-side brightness for dark areas.
* HealthTags - Shows health values in player nametags.
* MobHealth - Displays health information for mobs.
* MobOwners - Shows ownership information for tamed and ownable entities.
* NameTags - Improves nametag visibility and readability.
* NoBackground - Removes dark GUI and inventory backgrounds.
* NoFireOverlay - Removes the fire overlay while burning.
* NoShieldOverlay - Moves the shield overlay to improve visibility.
* NoVignette - Removes the dark screen-edge vignette.
* NoWeather - Changes or disables client-side weather and time visuals.
* NoFog - Removes or reduces distance fog.
* NoOverlay - Removes selected screen overlays.
* NoPumpkin - Removes the pumpkin overlay while wearing a carved pumpkin.
* MeasurementESP - Draws a precise measurement box along the look direction.
* PotESP - Finds suspicious decorated pots and displays their contents with optional alerts.
* ProjectileESP - Highlights projectiles with owner, type, filtering, and color options.
* RenderAdjust - Provides configurable client-side rendering adjustments.
* RoofESP - Highlights usable roof and bedrock-area spaces.
* SkyBuildESP - Finds high-altitude builds in supported dimensions.
* SpawnRadius - Displays the world spawn protection radius.
* StasisDetector - Finds likely ender-pearl stasis chambers and renders them with optional alerts.
* Trajectories - Shows predicted projectile paths.
* TrialSpawnerESP - Highlights trial spawners and related trial structures.
* Viewmodel - Adjusts first-person item position and rendering.
* Waypoints - Creates and displays world markers, death points, and shared ping locations.
* SpawnerESP - Highlights ordinary mob spawners with ESP boxes or tracers and shows their mob type and distance.
* SoundMute - Selectively mutes Minecraft sounds.

### Creative/OP Only

* NBTEditor - Reads, edits, creates, and applies item NBT through a dedicated editor screen with syntax-aware editing, validation, formatting/minification, preset management, and built-in presets.
* Includes Airstrike+, ArmorStandImages, AutoCommand, AutoDisplays, AutoNames, AutoScoreboard, AutoTexts, AutoTitles, Boom+, ExplosionAura, ForceOPBook, ForceOPSign, ForceTP, HandOfGod, MultiverseAnnihilator, OPServerKillModule, OPplayerTPmodule, UUIDBan, and Voider+. Credits to [Trouser-Streak](https://github.com/etianl/Trouser-Streak/wiki/TrouserOP-Creative-Modules).

### Intelligence

* BedrockStash - Finds usable spaces within bedrock for hiding storage.
* Breadcrumbs - Tracks and renders the player’s travel path.
* LivestreamDetector - Detects livestreamers in the player list.
* LogoutSpots - Marks locations where players disconnected.
* Mapa - Displays a rendered world map with supported information.
* NewChunks - Highlights newly generated chunks around the player.
* NewerNewChunks - Provides an alternative chunk-generation detector with additional classification controls.
* OppStats - Tracks observed opponent equipment changes and history.
* SimulationSonar - Detects unusual simulation activity in loaded chunks that may indicate distant or hidden activity.
* StaffMonitor - Detects staff-related gamemode changes, missing tab-list players, configured staff names, and vanish cycles; includes toast alerts and an Ignore friends setting.
* TextureRotator - Randomizes, customizes, or disables coordinate-based block texture rotations and offsets.
* ServerIntel - Replaces CommandScanner with a dashboard for command scans, plugin scans, a safer legacy plugin scan, verbose server fingerprints, manual packet commands, and saved per-server results.

### Tools

* AntiCheatDetect - Identifies common anti-cheat behavior and setback events.
* CheatDetector - Reports suspicious nearby player movement and combat.
* EntityCount - Displays per-chunk entity-count labels and thresholds.
* GameStats - Shows FPS, TPS, ping, play time, packet rate, distances, kills, XP, and session statistics.
* HideModMenu - Hides selected client entries from the Mod Menu.
* HideWurst - Removes selected client indicators from the screen.
* PacketRate - Displays packet rate and can queue or drop packets above a configured limit.
* UI-Utils - Adds small interface and inventory workflow utilities.

### Fun

* CustomTotem - Replaces Totems of Undying with miniature 3D player models using a selected Minecraft skin, with optional automatic switching to the skin of the last player killed.
* Derp - Randomizes the player’s server-facing head rotation.
* FunCreepers - Turns nearby creeper explosions into colorful fireworks and particle effects.
* HeadRoll - Continuously moves the player’s server-facing head pitch in a nodding motion.
* LSD - Applies a psychedelic post-processing effect to the game view.
* MileyCyrus - Automatically toggles sneaking to create a configurable twerking animation.
* NecoMode - Provides Neco-themed rendering controls with player and mob filtering options.
* RainbowUI - Applies animated rainbow coloring to the client interface.
* SkinDerp - Randomly toggles player skin layers on and off.
* Tired - Continuously changes the player’s server-facing head pitch.

### Other

* AltGUI - Provides an alternative configurable graphical interface for browsing and configuring features.
* AntiAFK - Simulates configurable activity to avoid AFK detection.
* Antisocial - Disconnects when configured players enter range.
* AutoFish - Automates fishing and can switch to better rods.
* AutoLibrarian - Automates librarian-villager training for selected enchanted books.
* AutoReconnect - Reconnects after a disconnect.
* AutoTrader - Automates repetitive villager trading interactions.
* ChorusFruit - Automatically consumes configured chorus-fruit variants when selected danger, damage, health, or player-range conditions are met.
* ClickGUI - Provides the graphical hack and settings interface.
* DamageDetect - Reports what damaged the player and where it happened.
* FeedAura - Feeds nearby animals when applicable.
* GlobalToggle - Provides global settings for ESP/tracer range and source filters, including a player/bot ignore list used by NiceWurst-supported player-alert and display features.
* InstantCommand - Repeatedly sends a configured command immediately after joining a server.
* Navigator - Provides searchable feature navigation and keybind management.
* NBTFilter - Protects against oversized NBT, item, inventory, container, and packet data with configurable safety limits.
* NoGoZone - Creates persistent protected areas that prevent the player from re-entering selected chunks after leaving them.
* Panic - Disables enabled hacks as an emergency action.
* PortalGUI - Allows GUI interaction while inside portals.
* SafeTP - Uses a temporary Blink period while issuing a teleport command.
* ShearAura - Shears configured entities and removes configurable equipment such as wolf armor, carpets, harnesses, saddles, and armor.
* TooManyHax - Restricts risky feature combinations and unwanted features.
* Towny - Automatically toggles configured Towny PvP commands around player attacks.
* WebhookAlert - Sends configurable Discord webhook alerts for player and world detections.
* RemoteEChest - Opens the linked Ender Chest remotely and supports configurable keybinds.
* XPGUI - Provides an alternative Windows XP-style feature interface.

### Items

* AntiBreak - Prevents damageable tools from being used below a configurable durability threshold.
* AntiDrop - Prevents accidental drops of selected items and blocks queued drop-key presses.
* AutoDisenchant - Feeds items into a grindstone to remove enchantments.
* AutoDrop - Discards unwanted inventory items, including an optional packet-only mode.
* AutoEat - Eats automatically at configured hunger or health thresholds, with controls for flying, targets, and walls.
* AutoLoot - Upgrades armor and equipment from valuable drops and optionally from opened chests and shulker boxes.
* AutoSwitch - Automatically switches to the best suitable item for an action.
* AutoSteal - Takes matching items from opened chests and shulker boxes.
* ChestSearch - Searches opened containers for matching items and highlights useful containers.
* EnchantmentHandler - Displays enchantment breakdowns in container screens, tooltips, and Chest Search results.
* InventorySorter - Sorts and stacks items in containers or the player inventory.
* ItemHandler - Provides a HUD and GUI for inspecting nearby dropped items and entity/item ownership data.
* JoinDrop - Drops selected item types shortly after joining a server.
* LootSearch - Exports and searches structure loot-table information through the SeedMapper interface.
* LootSorter - Automatically sorts items between selected source and destination containers using configurable categories, exact-item rules, custom filters, pathfinding, and saved layouts.
* QuickShulker - Places, fills, and breaks shulkers to move inventory quickly.
* RemoteEChest - Opens an Ender Chest remotely without a physical chest.
* Restock - Refills configured inventory and hotbar items from storage.
* SignFramePT - Forwards interactions through item frames or signs to the block behind them.
* SusNoMore - Reveals suspicious sand and gravel loot and can automatically break it.
* UseItemSpam - Repeatedly uses selected item types with configurable delays and modes.
* XCarry - Keeps the extra crafting-grid slots usable and can empty them safely.

### AltGUI

- Now features the new AltGUI which is available by pressing your right ALT key!

![AltGUI](https://i.imgur.com/JrHFqZN.png)

### XPGUI

- Remember Windows XP!?
  
![XPGUI](https://i.imgur.com/d5iDhwj.png)

## Reminder
This is **NOT** a cheat, you **CANNOT** see ESP highlights through walls. This mod complies with section 3 of the [Modrinth Content Rules](https://modrinth.com/legal/rules).

> All other [Wurst7-CevAPI](https://github.com/cev-api/Wurst7-CevAPI) hacks are excluded from the UI and *cannot* be toggled even via commands - They simply do not exist from NiceWurst's perspective! 

---

## Prerequisites

| Requirement | Description |
|--------------|-------------|
| **Java 21 JDK** | Required for Minecraft 1.21.10 and Fabric. Set `JAVA_HOME` accordingly. |
| **Git** | Used to clone and update the repo. |
| **Gradle Wrapper** | Included (`gradlew.bat` / `./gradlew`). No global install needed. |
| **~4 GB Free Disk Space** | For caches and build outputs. |
| **Fabric for MC1.21.10** | Lightweight modding framework and loader required to run client-side mods like Wurst7 and NiceWurst. Install the Fabric Loader for Minecraft 1.21.10 and use a compatible Fabric API version (e.g. 0.137.0 + 1.21.10). |

---

## Repository Layout

All NiceWurst logic lives **inside** the main Wurst7-CevAPI repo:

~~~
Wurst7-CevAPI/
├─ build.gradle                       # Contains the NiceWurst build flag logic
├─ src/main/java/net/wurstclient/nicewurst/NiceWurstModule.java
├─ src/main/resources/fabric.mod.json # Rebranded metadata
└─ … (rest of Wurst7-CevAPI source)
~~~

No extra repository is needed — the flag toggles everything automatically.

---

## Quick Build

~~~bash
git clone https://github.com/cev-api/Wurst7-CevAPI.git
cd Wurst7-CevAPI
./gradlew build -Pnicewurst=1     # Windows: gradlew.bat build -Pnicewurst=1
~~~

After building, check `build/libs/` for:

~~~
NiceWurst-v7.51-MC1.21.10.jar
NiceWurst-v7.51-MC1.21.10-sources.jar
~~~

Drop the `NiceWurst-v7.51-MC1.21.10.jar` into your `.minecraft/mods/` folder to test.

---

## Testing Your Build

1. Copy `NiceWurst-v7.51-MC1.21.10.jar` into `.minecraft/mods/`.  
2. Launch Fabric 1.21.10 — the HUD should say **“NiceWurst 7”**.  
3. Confirm `.minecraft/nicewurst/` exists with:
   - `enabled-hacks.json`
   - `keybinds.json`
4. Verify missing UI elements (Alt Manager, Anti-Fingerprint).  
5. Enable a few allowed hacks, restart, and ensure they persist.  
6. Test render hacks — ESPs and tracers should *not* show through walls.

---

### 🎉 Done!
You’ve built your own **NiceWurst** client.  
Tweak the whitelist, update the branding if desired, then rebuild with:

```bash
./gradlew build -Pnicewurst=1
```

## Wurst Addon API

This Wurst fork now supports Meteor-style addons through a custom entrypoint using Fabric.

- Entrypoint key: `wurst`
- Entrypoint class type: `net.wurstclient.addons.WurstAddon`
- Registration API:
  - `addHack(Hack hack)`
  - `addCommand(Command command)`
  - `addOtherFeature(OtherFeature feature)`

Minimal example:

```java
public final class MyAddon extends WurstAddon
{
	@Override
	public void onInitialize()
	{
		addHack(new MyHack());
		addCommand(new MyCommand());
	}
}
```

`fabric.mod.json` entrypoint example:

```json
"entrypoints": {
  "wurst": ["com.example.addon.MyAddon"]
}
```

A ready-to-publish starter project is included here: [https://github.com/cev-api/Wurst-Addon-Template](https://github.com/cev-api/Wurst-Addon-Template)

