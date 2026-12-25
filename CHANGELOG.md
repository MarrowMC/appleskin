# Changelog

All notable changes to this unofficial Marrow port of AppleSkin are documented here.

## 2026-12-26 v0.0.2

### Highlights

- **Mod Menu Integration**: Open the AppleSkin config screen directly from Mod Menu's Configure button on both the Title Screen and the Pause Menu, and return cleanly to Mod Menu when you click Done, click Cancel, or press Escape. ([#2](https://github.com/MarrowMC/appleskin/pull/2))
- **Mod Catalog Metadata and Icon**: AppleSkin now displays its 64x64 upstream icon, description, author and contributor credits, and project links in Mod Menu. ([#2](https://github.com/MarrowMC/appleskin/pull/2))
- **Command Tab-Completion**: Added declarative client command registration for `/appleskin` and its `config`, `reload`, and `reset` subcommands. ([#2](https://github.com/MarrowMC/appleskin/pull/2))

### Config & UI

#### Improvements

- Added `on_screen_lifecycle` (`.ScreenLifecycle`) handling `SCREEN_EVENT_OPEN_CONFIG` via `Ui.open_local_screen_ex` with `SCREEN_FLAG_ALLOW_OVER_MENU` and `SCREEN_FLAG_MENU_BG` (plus `SCREEN_FLAG_PAUSE` when `SCREEN_EV_IN_WORLD` is set), and `SCREEN_EVENT_CLOSE` cleanup. ([#2](https://github.com/MarrowMC/appleskin/pull/2))
- Added `MCAT` manifest metadata (`has_config_screen: true`, `description`, `icon`, `repo`, `homepage`, `issues`, `authors`, `contributors`, `links`, `namespaces`) reusing the existing Unlicense `assets/appleskin/appleskin.png` icon, and bumped `sdk` to `^0.3.8`. ([#2](https://github.com/MarrowMC/appleskin/pull/2))
- Declared the client-side `appleskin` command tree in `marrow.blood` (`commands:`) for `config`, `reload`, and `reset`. ([#2](https://github.com/MarrowMC/appleskin/pull/2))

#### Bug fixes

- Guarded config screen rendering and `Escape` handling on `Ui.gui_screen_id() == CONFIG_SCREEN_ID` and cancelled handled `Escape` events so closing AppleSkin's config screen returns to a parent screen (such as Mod Menu) instead of closing both or exiting while paused. ([#2](https://github.com/MarrowMC/appleskin/pull/2))

**Full Changelog**: https://github.com/MarrowMC/appleskin/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

Initial unofficial, clean-room Marrow port of [squeek502/AppleSkin](https://github.com/squeek502/AppleSkin) `3.0.10` (`26.4-fabric`, `8898bc3df4c1df562e1ac0cabad95ec781884a73`, Unlicense) for standalone vanilla Minecraft `26.4.1`. Not made by, endorsed by, or affiliated with `squeek502`. Requires Marrow `v0.3.8+` (post-`v0.3.7` `259ac118`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`).

### Highlights

- **Embedded Food Value Tooltips**: Hover any vanilla, modded, or component-patched food to see hunger shanks and saturation icons directly inside the tooltip, always or while holding Shift. ([#1](https://github.com/MarrowMC/appleskin/pull/1))
- **Exhaustion Underlay and Saturation Overlay**: See your current saturation as a golden outline over the hunger bar and your exhaustion as a striped progress bar drawn strictly behind the shanks. ([#1](https://github.com/MarrowMC/appleskin/pull/1))
- **Held-Food Hunger and Health Previews**: Hold any food in your main hand or off-hand to preview flashing hunger, saturation, and estimated health hearts, including Regeneration effects and `natural_health_regeneration`. ([#1](https://github.com/MarrowMC/appleskin/pull/1))
- **Live F3 Food Stats and Config Screen**: View live `Hunger`, `Saturation`, and `Exhaustion` under `Food Stats` (`appleskin:food_stats`) in F3, and change all 9 options in-game with `/appleskin`. ([#1](https://github.com/MarrowMC/appleskin/pull/1))

### HUD & Tooltips

#### Improvements

- Added embedded `ClientTooltipComponent` food-value tooltips via `.ItemTooltip` reading live `minecraft:food`, `minecraft:consumable`, and `minecraft:tooltip_display` components, with half-icons, harmful/rotten green shanks, `FoodOutline` variants, negative red saturation icons, `0.75x` `xN` overflow labels, and `Ui.tooltip_show_item` support. ([#1](https://github.com/MarrowMC/appleskin/pull/1))
- Added the `81x9` exhaustion underlay in `HUD_PHASE_PRE_FOOD` strictly behind vanilla hunger shanks, and moved the golden saturation overlay into `HUD_PHASE_POST_FOOD` behind `PauseScreen` blur, `InventoryScreen`, `ChatScreen`, and toasts with 0-pixel alignment at both `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). ([#1](https://github.com/MarrowMC/appleskin/pull/1))
- Added pulsing held-food hunger and saturation previews (main hand and off-hand, honoring `canAlwaysEat`, harmful effects, and `maxHudOverlayFlashAlpha`) and estimated-health heart previews in `HUD_PHASE_POST_HEALTH` using exact Minecraft `26.4.1` `FoodData` math plus `minecraft:regeneration` consume effects, hardcore hearts, and absorption rows. ([#1](https://github.com/MarrowMC/appleskin/pull/1))
- Matched vanilla low-health and zero-saturation HUD icon shake using `HudPhaseContext.gui_ticks` and a 48-bit `LegacyRandomSource`-compatible PRNG (`JavaRandom`), and suppressed food-bar overlays in Creative, Spectator, F1, and while riding a living mount with a health bar. ([#1](https://github.com/MarrowMC/appleskin/pull/1))
- Registered `appleskin:food_stats` (`Food Stats`) in `BuiltInClientRegistries.DEBUG_SCREEN_ENTRY` with change-tracked `Hunger`, `Saturation` (`#.##`), and `Exhaustion` (`0.00/4`) facts. ([#1](https://github.com/MarrowMC/appleskin/pull/1))

### Networking & Config

#### Improvements

- Added delta-throttled server-to-client sync for `appleskin:saturation`, `appleskin:exhaustion` (`>= 0.01` threshold), and `appleskin:natural_regeneration` (including `false` on join), with strict fail-closed decoding and graceful client-only fallback. ([`af054ca`](https://github.com/MarrowMC/appleskin/commit/af054ca), [#1](https://github.com/MarrowMC/appleskin/pull/1))
- Added all 9 upstream client config options persisted in `config/appleskin.bcfg`, a native `kit_vanilla` config screen opened via `/appleskin` (`config`, `reload`, `reset`), and all 22 upstream locale files plus 3 original Unlicense PNG textures. ([`af054ca`](https://github.com/MarrowMC/appleskin/commit/af054ca), [#1](https://github.com/MarrowMC/appleskin/pull/1))

### Public API

#### Improvements

- Exported reflection-free Blood event structs mirroring upstream `squeek.appleskin.api.event.*` (`FoodValuesEvent`, `ExhaustionOverlayEvent`, `SaturationOverlayEvent`, `HungerRestoredOverlayEvent`, `HealthRestoredOverlayEvent`, `TooltipOverlayPreEvent`, `TooltipOverlayRenderEvent`). ([`af054ca`](https://github.com/MarrowMC/appleskin/commit/af054ca))

**Full Changelog**: https://github.com/MarrowMC/appleskin/commits/v0.0.1
