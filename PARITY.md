# AppleSkin Parity Manifest

- **Upstream:** `https://github.com/squeek502/AppleSkin`
- **Branch / Version:** `26.4-fabric` / `3.0.10` (cross-checked `26.4-neoforge` `ModConfig.java`: identical 9 options)
- **Pinned commit SHA:** `8898bc3df4c1df562e1ac0cabad95ec781884a73` (2026-12-15)
- **License:** `Unlicense` (blob `cf1ab25da0349f84a3fdd40032f0ce99db813b8b`, zero nested licenses)
- **Target:** Standalone vanilla Minecraft `26.4.1`, Marrow SDK snapshot `f2ab81b0` (`SDK_SCHEMA_HASH = 0x04393F27529464E3`)
- **Mod ID / Namespace:** `appleskin` / `appleskin`

## Summary Counts

| Surface | Upstream Count | `done` | `blocked` | `todo` |
| --- | ---: | ---: | ---: | ---: |
| 1. Blocks | 0 | 0 | 0 | 0 |
| 2. Items | 0 | 0 | 0 | 0 |
| 3. Creative tabs | 0 | 0 | 0 | 0 |
| 4. Recipes | 0 | 0 | 0 | 0 |
| 5. Data and worldgen | 0 | 0 | 0 | 0 |
| 6. Entities, effects, fluids, particles | 0 | 0 | 0 | 0 |
| 7. GUIs, HUDs, tooltips, and F3 | 8 | 1 | 7 | 0 |
| 8. Keybinds (modifier checks) | 2 | 2 | 0 | 0 |
| 9. Commands | 0 (1 port config cmd) | 1 | 0 | 0 |
| 10. Config options | 9 | 9 | 0 | 0 |
| 11. Networking (S2C payloads) | 3 | 1 | 2 | 0 |
| 12. Visuals and textures | 3 PNGs | 3 | 0 | 0 |
| 13. Audio | 0 | 0 | 0 | 0 |
| 14. Localization | 22 locales (23 `en_us` keys) | 22 | 0 | 0 |
| 15. Cross-mod interop / API | 7 event types + JEI tooltip | 7 | 1 | 0 |
| 16. Security / math invariants | 6 | 6 | 0 | 0 |

Total tracked items: **62** (`52` `done`, `10` `blocked`, `0` `todo`).
Release `v0.0.1` is **held** until all `10` blocked rows reach `done` and pass the full live `26.4.1` E2E + video keyframe gate.

## 1-6. Content Surfaces (None in Upstream)

Upstream AppleSkin registers **0** blocks, **0** items, **0** creative tabs, **0** recipes, **0** tags/loot tables/advancements/worldgen/dimensions/trades, and **0** entities/effects/fluids/particles.

## 7. GUIs, HUDs, Tooltips, and F3 Debug Screen

| ID | Feature | Upstream Source | Blood Module | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| GUI-1 | In-game client config screen (all 9 options, hover tooltips, Reset/Cancel/Done, Escape close, scrollbar, exclusion rect) | `gui/AutoConfigIntegration.java`, `gui/ConfiguredConfigProvider.java`, `gui/ModMenuIntegration.java` | `config_screen.blood`, `hooks.blood` | `done` | Built with `kit_vanilla` dark-slate 9-slice panel, single recessed well, square checkboxes, notched slider. Opened via `/appleskin` or `/appleskin config` (standalone Marrow has no ModMenu/Cloth Config). |
| HUD-1 | Saturation overlay (golden outline over hunger bar, `u = 0/9/18/27`, `v = 0`, `9x9`, full/3q/half/quarter, hidden in Creative/Spectator/F1/mounted vehicle with health) | `client/HUDOverlayHandler.java` (`drawSaturationOverlay`), `mixin/HudMixin.java` (`extractFood` RETURN) | `hud.blood`, `hooks.blood` | `blocked:GAP-4,GAP-5,GAP-9` | Live-wired in `on_hud_2d` for `saturation > 0` using `appleskin:textures/icons.png`. Blocked for 100% parity on: `PostFood` stratum (behind `Screen`/`ChatScreen`/toasts), exact `vehicle_max_hearts` (`LivingEntity.showVehicleHealth()`), `Hud.getGuiTicks()`, and `ui48` non-divisible projection (`3440x1440` `guiScale: 3`). |
| HUD-2 | Exhaustion underlay (`81x9` striped bar at `v = 18`, `alpha = 0.75`, right-aligned, drawn **behind** vanilla hunger shanks) | `client/HUDOverlayHandler.java` (`onPreRenderFood`, `drawExhaustionOverlay`), `mixin/HudMixin.java` (`extractFood` HEAD) | `hud.blood` | `blocked:GAP-2,GAP-4,GAP-5` | `plan_exhaustion_underlay` and `draw_exhaustion_underlay` are implemented and unit-tested. Intentionally NOT drawn in `POST_GUI` `on_hud_2d` (would draw on top of shanks). |
| HUD-3 | Potential hunger & saturation restored overlay (flashing preview for main-hand/off-hand food, `0.25 * alpha` empty bg, half/full, rotten/hunger-effect variant, `canAlwaysEat`, `maxHudOverlayFlashAlpha`) | `client/HUDOverlayHandler.java` (`onRenderFood`, `drawHungerOverlay`, `HeldFoodCache`, `onClientTick`) | `food.blood`, `hud.blood` | `blocked:GAP-1,GAP-4,GAP-5,GAP-6` | `FlashState`, `select_held_food`, `compute_saturation_gained`, `plan_hunger_overlay`, and `draw_hunger_overlay` are implemented and unit-tested. No hardcoded food table. |
| HUD-4 | Potential health restored overlay (flashing hearts, exact MC `26.4.1` `FoodData` fast/slow regen + `REGENERATION` consume effect, `naturalRegeneration`, hardcore, absorption rows, suppressed in Peaceful / `food >= 18` / Poison / Wither / Regeneration / `>1000` hearts) | `client/HUDOverlayHandler.java` (`onRenderHealth`, `drawHealthOverlay`, `shouldShowEstimatedHealth`), `helpers/FoodHelper.java`, `mixin/HudMixin.java` (`extractHearts` RETURN) | `food.blood`, `hud.blood` | `blocked:GAP-1,GAP-2,GAP-3,GAP-4,GAP-5,GAP-6` | `estimate_natural_regen_health`, `estimate_regen_effect_health`, `estimate_health_increment`, `should_show_estimated_health`, `plan_health_overlay`, and `draw_health_overlay` are implemented and unit-tested. |
| HUD-5 | Vanilla HUD icon shake/bob parity (`LegacyRandomSource` seeded with `(long)(guiTicks * 312871)`, combined heart + food PRNG stream, `showVanillaAnimationsOverlay`) | `client/HUDOverlayHandler.java` (`OffsetsCache`) | `lib.blood` (`JavaRandom`), `hud.blood` (`BarOffsets`) | `blocked:GAP-5` | `JavaRandom` and `BarOffsets.generate` verified bit-for-bit against JDK 25 (including `i32` wrap and MC `26.4.1` `ceil(hp) + ceil(abs) <= 4`). Blocked on live `Hud.getGuiTicks()` and `displayHealth`. |
| TIP-1 | Food value tooltip component (`20px` height, right-to-left `9x9` hunger shanks + `FoodOutline` 5 states + `0.25` faint default + rotten variant + `7x7` gold/red saturation icons + `0.75x` `xN` overflow, `hideTooltip` & creative flag, Shift vs always) | `client/TooltipOverlayHandler.java`, `mixin/ItemStackMixin.java`, `mixin/ClientTooltipComponentMixin.java` | `tooltip.blood` | `blocked:GAP-1,GAP-6,GAP-7` | `should_show_tooltip`, `compute_tooltip_layout`, `FoodOutline`, `plan_tooltip_quads`, `plan_tooltip_texts`, and `render_tooltip_overlay` are implemented and unit-tested. |
| DBG-1 | F3 debug screen entry `appleskin:food_stats` (group `"Food Stats"`: `Hunger`, `Saturation` `#.##`, `Exhaustion` `0.00/4`) | `client/DebugInfoHudEntry.java`, `AppleSkin.java` | `debug_info.blood` | `blocked:GAP-2,GAP-8` | `build_debug_food_facts` and `DecimalFormat` half-even formatters verified against JDK 25. Blocked on `BuiltInClientRegistries.DEBUG_SCREEN_ENTRY` registration and `exhaustionLevel`. |


## 8. Keybinds and Modifier Checks

Upstream registers **0** rebindable `KeyMapping` entries; it checks Shift and Ctrl directly in `helpers/KeyHelper.java`.

| ID | Feature | Upstream Source | Blood Module | Status |
| --- | --- | --- | --- | --- |
| KEY-1 | Shift check (left/right Shift + `MOD_SHIFT`) | `helpers/KeyHelper.java` (`isShiftKeyDown`) | `lib.blood` (`is_shift_down`) | `done` |
| KEY-2 | Ctrl check (left/right Ctrl + `MOD_CTRL`, plus `MOD_SUPER` on macOS) | `helpers/KeyHelper.java` (`isCtrlKeyDown`) | `lib.blood` (`is_ctrl_down`) | `done` |

## 9. Commands

Upstream registers **0** server or client commands. Because standalone Marrow has no ModMenu button yet, this port adds one client-only command via `HOOK_CLIENT_COMMAND` (cancelled locally, never sent to the server):

| ID | Command | Subcommands | Permission | Status |
| --- | --- | --- | --- | --- |
| CMD-1 | `/appleskin` | *(none)*, `config`, `reload`, `reset` | Client-only (local player config) | `done` |

## 10. Config Options (`config/appleskin.bcfg`)

All 9 options from `ModConfig.java` (client-side, live-reloadable via `on_config_reload` and `/appleskin reload`, no restart required):

| ID | Key | Type | Default | Range | Status |
| --- | --- | --- | --- | --- | --- |
| CFG-1 | `showFoodValuesInTooltip` | `bool` | `true` | `bool` | `done` |
| CFG-2 | `showFoodValuesInTooltipAlways` | `bool` | `true` | `bool` | `done` |
| CFG-3 | `showSaturationHudOverlay` | `bool` | `true` | `bool` | `done` |
| CFG-4 | `showFoodValuesHudOverlay` | `bool` | `true` | `bool` | `done` |
| CFG-5 | `showFoodValuesHudOverlayWhenOffhand` | `bool` | `true` | `bool` | `done` |
| CFG-6 | `showFoodExhaustionHudUnderlay` | `bool` | `true` | `bool` | `done` |
| CFG-7 | `showFoodHealthHudOverlay` | `bool` | `true` | `bool` | `done` |
| CFG-8 | `showVanillaAnimationsOverlay` | `bool` | `true` | `bool` | `done` |
| CFG-9 | `maxHudOverlayFlashAlpha` | `f32` | `0.65` | `0.0..=1.0` | `done` |

*(Note: `en_us.json` still carries legacy `showFoodDebugInfo` strings from pre-26.x, which are preserved in `assets/appleskin/lang/`, while upstream `26.4-fabric` and `26.4-neoforge` `ModConfig.java` both omit it in favor of `BuiltInClientRegistries.DEBUG_SCREEN_ENTRY`.)*

## 11. Networking (S2C Only; 0 C2S)

| ID | Channel | Direction | Wire Layout | Trigger | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| NET-1 | `appleskin:saturation` | S2C | 4 B BE `f32` | Join (cache clear) + any exact change | `done` | Wired live in `on_server_tick`, `on_player_join`, `on_player_leave`, and `on_net_s2c`. Graceful client-only fallback to `PlayerVitals.saturation`. |
| NET-2 | `appleskin:exhaustion` | S2C | 4 B BE `f32` | Join (cache clear) + `abs(delta) >= 0.01f` | `blocked:GAP-2` | Codec, `ServerSyncTracker`, `sync_player_exhaustion`, and `on_net_s2c` receiver are done and tested; server read awaits `FoodData.exhaustionLevel`. |
| NET-3 | `appleskin:natural_regeneration` | S2C | 1 B (`0x00`/`0x01`) | Gamerule change; `false` on join when `false` | `blocked:GAP-3` | Codec, `ServerSyncTracker`, `sync_natural_regeneration`, `on_player_join` send, and `on_net_s2c` receiver are done and tested; server read awaits `GameRules.NATURAL_HEALTH_REGENERATION`. |

## 12. Visuals and Textures

| ID | Asset | Dimensions | License | Status |
| --- | --- | --- | --- | --- |
| TEX-1 | `assets/appleskin/appleskin.png` | `64x64` (420 B) | Unlicense | `done` |
| TEX-2 | `assets/appleskin/textures/icons.png` | `256x256` (480 B) | Unlicense | `done` |
| TEX-3 | `assets/appleskin/textures/gui/sprites/tooltip_hunger_outline.png` | `9x9` (106 B) | Unlicense | `done` |

Vanilla sprites (`minecraft:hud/food_*`, `minecraft:hud/heart/*`) are NOT bundled; referenced by ID in `textures.blood` (blocked on `GAP-6` for host loading).

## 13. Audio

Upstream contains **0** `sounds.json` files and **0** `.ogg` files.

## 14. Localization (22 Locales)

All 22 upstream JSON files copied verbatim and verified valid JSON (compiled to `mloc2 = 426` entries in `appleskin.clot`, zero em dashes):
`cs_cz` (13), `de_de` (23), `en_us` (23), `es_ar` (23), `es_cl` (23), `es_ec` (23), `es_es` (23), `es_mx` (23), `es_uy` (23), `es_ve` (23), `fr_fr` (13), `hy_am` (13), `ja_jp` (23), `ko_kr` (13), `pl_pl` (13), `pt_br` (23), `ru_ru` (13), `tr_tr` (13), `uk_ua` (13), `vi_vn` (23), `zh_cn` (23), `zh_tw` (23). Status: `done` (22/22).

## 15. Cross-Mod Interop and Public API

| ID | Surface | Upstream Source | Blood Module | Status |
| --- | --- | --- | --- | --- |
| API-1 | `FoodValuesEvent` | `api/event/FoodValuesEvent.java` | `api.blood` | `done` |
| API-2 | `ExhaustionOverlayEvent` | `api/event/HUDOverlayEvent.java` | `api.blood` | `done` |
| API-3 | `SaturationOverlayEvent` | `api/event/HUDOverlayEvent.java` | `api.blood` | `done` |
| API-4 | `HungerRestoredOverlayEvent` | `api/event/HUDOverlayEvent.java` | `api.blood` | `done` |
| API-5 | `HealthRestoredOverlayEvent` | `api/event/HUDOverlayEvent.java` | `api.blood` | `done` |
| API-6 | `TooltipOverlayPreEvent` | `api/event/TooltipOverlayEvent.java` | `api.blood` | `done` |
| API-7 | `TooltipOverlayRenderEvent` | `api/event/TooltipOverlayEvent.java` | `api.blood` | `done` |
| INT-1 | JEI / recipe-viewer item tooltip rendering | `mixin/JEIRenderHelperMixin.java` | `tooltip.blood` | `blocked:GAP-1,GAP-6,GAP-7` |

## 16. Security and Math Invariants

| ID | Invariant | Status |
| --- | --- | --- |
| SEC-1 | Zero C2S packets; server never trusts client food/saturation/exhaustion state | `done` |
| SEC-2 | S2C decoders reject wrong length, `NaN`, `+/-Inf`, `< 0`, `> 1024`, non-`0/1` bool; normalize `-0.0` to `+0.0` | `done` |
| SEC-3 | S2C drain bounded to `64` packets/channel/hook; server tracker bounded to `256` players with leave + sweep eviction | `done` |
| SEC-4 | `estimate_natural_regen_health` safe against `NaN`, `Inf`, subnormals, `1e-30` `i32` overflow, negative/huge exhaustion (bounded loops) | `done` |
| SEC-5 | `BarOffsets` disables heart rendering cleanly on `NaN`/`Inf`/`>1000` hearts; `compute_tooltip_layout` safe on `i32.MIN` | `done` |
| SEC-6 | Session-only config screen state (never persisted); cleared on `on_world_load` and `on_shutdown`; zero ghost screens; zero-alloc hot paths | `done` |

## Core Gap Index

| Gap ID | Summary |
| --- | --- |
| `GAP-1` | Expose `minecraft:food`, `minecraft:consumable` (including `ApplyStatusEffectsConsumeEffect`), and `minecraft:tooltip_display` data components |
| `GAP-2` | Expose `FoodData.exhaustionLevel` (zero-reflection) and `PLAYER_FLAG_INVULNERABLE` in `WorldRead` / `PlayerVitals` |
| `GAP-3` | Expose server `GameRules` query (`GameRules.NATURAL_HEALTH_REGENERATION`) in `WorldRead` |
| `GAP-4` | Add HUD-phase / stratum rendering (`PreFood` underlay, `PostFood` and `PostHealth` overlays inside `GuiRenderState`, behind `Screen`/blur/chat/toasts) |
| `GAP-5` | Expose vanilla HUD bar state (`Hud.getGuiTicks()`, anchors, `displayHealth`, `vehicleMaxHearts` / `showVehicleHealth()`, visibility flags) |
| `GAP-6` | Allow `Ui.sprite` / HUD / tooltip rendering to load vanilla `minecraft:textures/gui/sprites/**.png` (respecting resource packs, zero bundled Mojang art) |
| `GAP-7` | Add vanilla item tooltip component hook (`ClientTooltipComponent` injection & custom image/text block rendering, plus active tooltip stack query & JEI interop) |
| `GAP-8` | Support `BuiltInClientRegistries.DEBUG_SCREEN_ENTRY` registration and live `DebugGroup` fact updates for F3 |
| `GAP-9` | Fix `ui48` orthographic projection drift when `fb_w % gui_scale != 0` or `fb_h % gui_scale != 0` (for example `3440x1440` at `guiScale: 3`) |
