# AppleSkin Parity Manifest

- **Upstream:** `https://github.com/squeek502/AppleSkin`
- **Branch / Version:** `26.4-fabric` / `3.0.10` (cross-checked `26.4-neoforge` `ModConfig.java`: identical 9 options)
- **Pinned commit SHA:** `8898bc3df4c1df562e1ac0cabad95ec781884a73` (2026-12-15)
- **License:** `Unlicense` (blob `cf1ab25da0349f84a3fdd40032f0ce99db813b8b`, zero nested licenses)
- **Target:** Standalone vanilla Minecraft `26.4.1`, Marrow SDK snapshot `259ac118` (`marrow 0.3.7` + post-`v0.3.7` `#547`/`#548`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`, `ABI_SCHEMA_HASH = 0xC71B16CA7CAEF953`)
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
| 7. GUIs, HUDs, tooltips, and F3 | 8 | 8 | 0 | 0 |
| 8. Keybinds (modifier checks) | 2 | 2 | 0 | 0 |
| 9. Commands | 0 (1 port config cmd) | 1 | 0 | 0 |
| 10. Config options | 9 | 9 | 0 | 0 |
| 11. Networking (S2C payloads) | 3 | 3 | 0 | 0 |
| 12. Visuals and textures | 3 PNGs | 3 | 0 | 0 |
| 13. Audio | 0 | 0 | 0 | 0 |
| 14. Localization | 22 locales (23 `en_us` keys) | 22 | 0 | 0 |
| 15. Cross-mod interop / API | 7 event types + JEI tooltip | 8 | 0 | 0 |
| 16. Security / math invariants | 6 | 6 | 0 | 0 |

Total tracked items: **62** (`62` `done`, `0` `blocked`, `0` `todo`). **100% parity achieved.**

## 1-6. Content Surfaces (None in Upstream)

Upstream AppleSkin registers **0** blocks, **0** items, **0** creative tabs, **0** recipes, **0** tags/loot tables/advancements/worldgen/dimensions/trades, and **0** entities/effects/fluids/particles.

## 7. GUIs, HUDs, Tooltips, and F3 Debug Screen

| ID | Feature | Upstream Source | Blood Module | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| GUI-1 | In-game client config screen (all 9 options, hover tooltips, Reset/Cancel/Done, Escape close, scrollbar, exclusion rect) | `gui/AutoConfigIntegration.java`, `gui/ConfiguredConfigProvider.java`, `gui/ModMenuIntegration.java` | `config_screen.blood`, `hooks.blood` | `done` | Built with `kit_vanilla` dark-slate 9-slice panel, single recessed well, square checkboxes, notched slider. Opened via `/appleskin` or `/appleskin config` (verified at `1280x720` and `3440x1440`, plus save/quit/relaunch persistence). |
| HUD-1 | Saturation overlay (golden outline over hunger bar, `u = 0/9/18/27`, `v = 0`, `9x9`, full/3q/half/quarter, hidden in Creative/Spectator/F1/mounted vehicle with health) | `client/HUDOverlayHandler.java` (`drawSaturationOverlay`), `mixin/HudMixin.java` (`extractFood` RETURN) | `hud.blood`, `hooks.blood` | `done` | Wired in `on_hud_phase` (`HUD_PHASE_POST_FOOD`), replayed onto `GuiGraphicsExtractor` strictly behind `PauseScreen` blur, `InventoryScreen`, `ChatScreen`, and toasts. Verified 0 px drift at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`, 8x crop). |
| HUD-2 | Exhaustion underlay (`81x9` striped bar at `v = 18`, `alpha = 0.75`, right-aligned, drawn **behind** vanilla hunger shanks) | `client/HUDOverlayHandler.java` (`onPreRenderFood`, `drawExhaustionOverlay`), `mixin/HudMixin.java` (`extractFood` HEAD) | `hud.blood`, `hooks.blood` | `done` | Wired in `on_hud_phase` (`HUD_PHASE_PRE_FOOD`) using synced/local `FoodData.exhaustionLevel` (`WorldRead.player_exhaustion`). Verified live via real sprint-jump and 8x crops at both resolutions. |
| HUD-3 | Potential hunger & saturation restored overlay (flashing preview for main-hand/off-hand food, `0.25 * alpha` empty bg, half/full, rotten/hunger-effect variant, `canAlwaysEat`, `maxHudOverlayFlashAlpha`) | `client/HUDOverlayHandler.java` (`onRenderFood`, `drawHungerOverlay`, `HeldFoodCache`, `onClientTick`) | `food.blood`, `hud.blood`, `hooks.blood` | `done` | Wired in `HUD_PHASE_POST_FOOD` using `WorldRead.item_food`, `item_consume_effects`, and `player_can_eat` (zero hardcoded food table). Verified live on steak, golden carrot, golden apple (incl. full-hunger `canAlwaysEat` and off-hand), rotten flesh (green shanks), apple, bread (half-shank), and component-patched `minecraft:stick`. |
| HUD-4 | Potential health restored overlay (flashing hearts, exact MC `26.4.1` `FoodData` fast/slow regen + `REGENERATION` consume effect, `naturalRegeneration`, hardcore, absorption rows, suppressed in Peaceful / `food >= 18` / Poison / Wither / Regeneration / `>1000` hearts) | `client/HUDOverlayHandler.java` (`onRenderHealth`, `drawHealthOverlay`, `shouldShowEstimatedHealth`), `helpers/FoodHelper.java`, `mixin/HudMixin.java` (`extractHearts` RETURN) | `food.blood`, `hud.blood`, `hooks.blood` | `done` | Wired in `HUD_PHASE_POST_HEALTH` using `HUD_PHASE_FLAG_HARDCORE`, `WorldRead.world_info`, `WorldRead.player_effects`, and synced `natural_health_regeneration`. Verified live including toggling `natural_health_regeneration = false` (steak hearts disappear; golden apple Regen II 2 hearts remain). |
| HUD-5 | Vanilla HUD icon shake/bob parity (`LegacyRandomSource` seeded with `(long)(guiTicks * 312871)`, combined heart + food PRNG stream, `showVanillaAnimationsOverlay`) | `client/HUDOverlayHandler.java` (`OffsetsCache`) | `lib.blood` (`JavaRandom`), `hud.blood` (`BarOffsets`), `hooks.blood` | `done` | Uses exact `HudPhaseContext.gui_ticks`, `health`, `display_health`, `max_health`, and `absorption`. Verified bit-for-bit against JDK 25 and live at `3` HP (`1.5` hearts) on `3440x1440` (`guiScale: 3`, 8x crop, 0 px offset). |
| TIP-1 | Food value tooltip component (`20px` height, right-to-left `9x9` hunger shanks + `FoodOutline` 5 states + `0.25` faint default + rotten variant + `7x7` gold/red saturation icons + `0.75x` `xN` overflow, `hideTooltip` & creative flag, Shift vs always) | `client/TooltipOverlayHandler.java`, `mixin/ItemStackMixin.java`, `mixin/ClientTooltipComponentMixin.java` | `tooltip.blood`, `hooks.blood` | `done` | Wired in `on_item_tooltip` (`.ItemTooltip`, `TOOLTIP_KIND_LINES`) via `TooltipCmdBuilder` and `Ui.tooltip_add_component`. Verified live for steak, golden carrot, rotten flesh, bread, `Edible Stick`, `Mega Stick` (`x15`/`x0` at `0.75x`), and Shift-only mode at both resolutions. |
| DBG-1 | F3 debug screen entry `appleskin:food_stats` (group `"Food Stats"`: `Hunger`, `Saturation` `#.##`, `Exhaustion` `0.00/4`) | `client/DebugInfoHudEntry.java`, `AppleSkin.java` | `debug_info.blood`, `hooks.blood` | `done` | Registered via `Ui.debug_register_entry` (`DEBUG_ENTRY_FLAG_DEFAULT_IN_OVERLAY`) and updated on change via `Ui.debug_set_fact` / cleared via `Ui.debug_clear`. Verified live in F3 at `1280x720` and `3440x1440`. |

## 8. Keybinds and Modifier Checks

Upstream registers **0** rebindable `KeyMapping` entries; it checks Shift and Ctrl directly in `helpers/KeyHelper.java`.

| ID | Feature | Upstream Source | Blood Module | Status |
| --- | --- | --- | --- | --- |
| KEY-1 | Shift check (left/right Shift + `MOD_SHIFT` + `TOOLTIP_FLAG_SHIFT`) | `helpers/KeyHelper.java` (`isShiftKeyDown`) | `lib.blood` (`is_shift_down`), `hooks.blood` | `done` |
| KEY-2 | Ctrl check (left/right Ctrl + `MOD_CTRL`, plus `MOD_SUPER` on macOS) | `helpers/KeyHelper.java` (`isCtrlKeyDown`) | `lib.blood` (`is_ctrl_down`) | `done` |

## 9. Commands

Upstream registers **0** server or client commands. This port provides one client-only command via `HOOK_CLIENT_COMMAND` (cancelled locally, never sent to the server) to open and manage the config screen on standalone Marrow:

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
| NET-1 | `appleskin:saturation` | S2C | 4 B BE `f32` | Join (cache clear) + any exact change | `done` | Wired live via `WorldRead.player_vitals` + `Net.send_player` / `on_net_s2c`. Graceful client-only fallback to local `PlayerVitals.saturation`. |
| NET-2 | `appleskin:exhaustion` | S2C | 4 B BE `f32` | Join (cache clear) + `abs(delta) >= 0.01f` | `done` | Wired live via `WorldRead.player_exhaustion` + `Net.send_player` / `on_net_s2c`. Graceful client-only fallback to local `player_exhaustion`. |
| NET-3 | `appleskin:natural_regeneration` | S2C | 1 B (`0x00`/`0x01`) | Gamerule change; `false` on join when `false` | `done` | Wired live via `WorldRead.game_rule_bool(dim, xxh64("minecraft:natural_health_regeneration"))` in `on_server_tick` and `on_player_join`. |

## 12. Visuals and Textures

| ID | Asset | Dimensions | License | Status |
| --- | --- | --- | --- | --- |
| TEX-1 | `assets/appleskin/appleskin.png` | `64x64` (420 B) | Unlicense | `done` |
| TEX-2 | `assets/appleskin/textures/icons.png` | `256x256` (480 B) | Unlicense | `done` |
| TEX-3 | `assets/appleskin/textures/gui/sprites/tooltip_hunger_outline.png` | `9x9` (106 B) | Unlicense | `done` |

Vanilla sprites (`minecraft:hud/food_*`, `minecraft:hud/heart/*`) are NOT bundled; Marrow resolves them directly from the player's Minecraft `26.4.1` `ResourceManager` and active resource packs.

## 13. Audio

Upstream contains **0** `sounds.json` files and **0** `.ogg` files.

## 14. Localization (22 Locales)

All 22 upstream JSON files copied verbatim and verified valid JSON (compiled to `mloc2 = 426` entries in `appleskin.clot`, zero em dashes):
`cs_cz` (13), `de_de` (23), `en_us` (23), `es_ar` (23), `es_cl` (23), `es_ec` (23), `es_es` (23), `es_mx` (23), `es_uy` (23), `es_ve` (23), `fr_fr` (13), `hy_am` (13), `ja_jp` (23), `ko_kr` (13), `pl_pl` (13), `pt_br` (23), `ru_ru` (13), `tr_tr` (13), `uk_ua` (13), `vi_vn` (23), `zh_cn` (23), `zh_tw` (23). Status: `done` (22/22).

## 15. Cross-Mod Interop and Public API

AppleSkin declares `has_services: true` and `provides: ["appleskin.api.v1"]` in `marrow.blood` (`sdk: "^0.3.10"`) and dispatches all 7 events live on the `appleskin.events.v1` topic via `Core.service_emit`.

| ID | Surface | Upstream Source | Blood Module | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| API-1 | `FoodValuesEvent` | `api/event/FoodValuesEvent.java` | `api.blood`, `food.blood`, `hooks.blood` | `done` | `API_EV_FOOD_VALUES` (`1`), dispatched in `query_stack_food_with_events` (held food, tooltips, and `API_OP_QUERY_FOOD_VALUES`). |
| API-2 | `ExhaustionOverlayEvent` | `api/event/HUDOverlayEvent.java` | `api.blood`, `hooks.blood` | `done` | `API_EV_EXHAUSTION_OVERLAY` (`2`), dispatched in `render_phase_pre_food` (cancel, `exhaustion`, `x`/`y`). |
| API-3 | `SaturationOverlayEvent` | `api/event/HUDOverlayEvent.java` | `api.blood`, `hooks.blood` | `done` | `API_EV_SATURATION_OVERLAY` (`3`), dispatched in `render_phase_post_food` (cancel, `saturation_level`, `x`/`y`). |
| API-4 | `HungerRestoredOverlayEvent` | `api/event/HUDOverlayEvent.java` | `api.blood`, `hooks.blood` | `done` | `API_EV_HUNGER_RESTORED_OVERLAY` (`4`), dispatched in `render_phase_post_food` (cancel, `food`, `x`/`y`). |
| API-5 | `HealthRestoredOverlayEvent` | `api/event/HUDOverlayEvent.java` | `api.blood`, `hooks.blood` | `done` | `API_EV_HEALTH_RESTORED_OVERLAY` (`5`), dispatched in `render_phase_post_health` (cancel, `modified_health`, `x`/`y`). |
| API-6 | `TooltipOverlayPreEvent` | `api/event/TooltipOverlayEvent.java` | `api.blood`, `tooltip.blood`, `hooks.blood` | `done` | `API_EV_TOOLTIP_OVERLAY_PRE` (`6`), dispatched in `emit_tooltip_with_events` (cancel skips reserving space and skips `Render`; `modified_food` override). |
| API-7 | `TooltipOverlayRenderEvent` | `api/event/TooltipOverlayEvent.java` | `api.blood`, `tooltip.blood`, `hooks.blood` | `done` | `API_EV_TOOLTIP_OVERLAY_RENDER` (`7`), dispatched in `emit_tooltip_with_events` (cancel reserves a blank `(w, h)` spacer; `x`/`y` and `modified_food` override; component-local `(0, 0)` origin). |
| INT-1 | JEI / recipe-viewer item tooltip rendering | `mixin/JEIRenderHelperMixin.java` | `tooltip.blood`, `hooks.blood` | `done` | Handles `TOOLTIP_FLAG_SHOW_ITEM` identically to vanilla slot tooltips. |

### Service-Bus Contract and Marrow SDK Notes

- **Service (`appleskin.api.v1`):** `API_OP_VERSION` (`1`), `API_OP_REGISTER_LISTENER` (`2`), `API_OP_UNREGISTER_LISTENER` (`3`), and `API_OP_QUERY_FOOD_VALUES` (`4`, requires `marrow.CALLER_CAP_WORLD_READ`).
- **Two-step listener registration (zero-alloc fast path):** Downstream mods call `Core.service_subscribe(marrow.service_hash("appleskin.events.v1"), true)` and `Core.service_call(marrow.service_hash("appleskin.api.v1"), API_OP_REGISTER_LISTENER, encode_listener_mask_req(mask), mut out)`. Marrow `v0.3.22` has no `Core.service_has_subscribers(topic_hash)` probe, and `bmod_call_service_io` allocates `req_buf` and `resp_buf` `Vec<u8>` buffers on every `Core.service_emit` call. Gating on the bounded 64-slot `ApiListenerTable` keeps unsubscribed frames at 0 heap allocations and 0 vtable calls, preserves registrations across `on_world_load`, and isolates each mod slot on unregister.
- **Broadcast semantics:** `Core.service_emit` broadcasts the initial event payload to all subscribers in `(topo_rank, mod_slot)` order rather than chaining one subscriber's mutated payload into the next. AppleSkin folds valid replies in order using explicit `API_REPLY_FLAG_*` bits (`CANCEL` is sticky; `SET_POS` and `SET_VALUE` update only the flagged fields), and ignores malformed, truncated, non-finite, or out-of-range replies.
- **Tooltip render coordinates:** Because `HOOK_ITEM_TOOLTIP` (`TOOLTIP_KIND_LINES`) runs before Minecraft computes final tooltip screen placement, `TooltipOverlayRenderEvent` passes component-local `(0, 0)` coordinates.

*(Note: `on_item_tooltip` handles `TOOLTIP_FLAG_SHOW_ITEM` emitted by `Ui.tooltip_show_item` and `kit_vanilla.mc_item_tooltip_sdk` identically to vanilla slot tooltips. Mod Menu integration (`MCAT` metadata, `assets/appleskin/appleskin.png` icon, `has_config_screen: true`, `.ScreenLifecycle` `SCREEN_EVENT_OPEN_CONFIG`, and `commands:` tab-completion) shipped in `v0.0.2`.)*

## 16. Security and Math Invariants

| ID | Invariant | Status |
| --- | --- | --- |
| SEC-1 | Zero C2S packets; server never trusts client food/saturation/exhaustion state | `done` |
| SEC-2 | S2C decoders reject wrong length, `NaN`, `+/-Inf`, `< 0`, `> 1024`, non-`0/1` bool; normalize `-0.0` to `+0.0` | `done` |
| SEC-3 | S2C drain bounded to `64` packets/channel/hook; server tracker bounded to `256` players with leave + sweep eviction | `done` |
| SEC-4 | `estimate_natural_regen_health` safe against `NaN`, `Inf`, subnormals, `1e-30` `i32` overflow, negative/huge exhaustion (bounded loops) | `done` |
| SEC-5 | `BarOffsets` disables heart rendering cleanly on `NaN`/`Inf`/`>1000` hearts; `compute_tooltip_layout` safe on `i32.MIN` | `done` |
| SEC-6 | Session-only config screen state (never persisted); cleared on `on_world_load` and `on_shutdown`; zero ghost screens; zero-alloc hot paths | `done` |

## Resolved Core Gaps (`MarrowMC/marrow`)

| Gap ID | Resolution PR | Summary |
| --- | --- | --- |
| `GAP-1` | `MarrowMC/marrow#473` | `WorldRead.item_food` and `item_consume_effects` (`minecraft:food`, `minecraft:consumable`, `tooltip_display.hide_tooltip`) |
| `GAP-2` | `MarrowMC/marrow#465` | `WorldRead.player_exhaustion`, `player_can_eat`, `PLAYER_FLAG_INVULNERABLE`, `PLAYER_FLAG_FULLY_FROZEN` |
| `GAP-3` | `MarrowMC/marrow#465` | `WorldRead.game_rule_bool` (`minecraft:natural_health_regeneration`) |
| `GAP-4` | `MarrowMC/marrow#499` | `HOOK_HUD_PHASE` (`PRE_FOOD`, `POST_FOOD`, `POST_HEALTH`) replayed onto `GuiGraphicsExtractor` |
| `GAP-5` | `MarrowMC/marrow#499` | `HudPhaseContext` and `Ui.hud_bars` (`gui_ticks`, anchors, `display_health`, `max_health`, `vehicle_max_hearts`, flags) |
| `GAP-6` | `MarrowMC/marrow#404` | Vanilla GUI sprite resolution from `ResourceManager` (zero bundled Mojang art) |
| `GAP-7` | `MarrowMC/marrow#532` | `HOOK_ITEM_TOOLTIP` + `TooltipCmdBuilder` + `Ui.tooltip_add_component` (incl. `0.75x` scaled text and `tooltip_show_item`) |
| `GAP-8` | `MarrowMC/marrow#548` | `Ui.debug_register_entry`, `debug_set_fact`, `debug_clear` (`BuiltInClientRegistries.DEBUG_SCREEN_ENTRY`) |
| `GAP-9` | `MarrowMC/marrow#404` | Exact `fbw / gui_scale` `ui48` orthographic projection (0 px drift at `3440x1440` `guiScale: 3`) |
