# Changelog

All notable changes to this unofficial Marrow port of AppleSkin are documented here.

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
