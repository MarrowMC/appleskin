# AppleSkin (Unofficial Marrow Port)

![AppleSkin running on standalone vanilla Minecraft 26.4.1 with Marrow](docs/cover.webp)

Unofficial, clean-room [Marrow](https://marrowmc.com) port of [AppleSkin](https://github.com/squeek502/AppleSkin) (`3.0.10`, `26.4-fabric`, commit `8898bc3df4c1df562e1ac0cabad95ec781884a73`) written in Blood for standalone vanilla Minecraft `26.4.1`.

> **Unofficial port:** Not made by, endorsed by, or affiliated with `squeek502`. Original AppleSkin is dedicated to the public domain under the [Unlicense](LICENSE-UPSTREAM). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for full provenance.

## Features

Full 62/62 parity with upstream AppleSkin `3.0.10` (see [PARITY.md](PARITY.md)):

- **Food value tooltips:** Embedded hunger shank and saturation icon rows inside vanilla item tooltips (plus `Ui.tooltip_show_item` recipe-viewer tooltips). Reads real `minecraft:food`, `minecraft:consumable`, and `minecraft:tooltip_display` data components, so vanilla, modded, and component-patched items all work with zero hardcoded item tables. Includes half-icons, harmful/rotten green shanks, `FoodOutline` variants, negative red saturation icons, `0.75x` `xN` overflow labels, and always-on or Shift-only display.
- **HUD saturation overlay:** Golden outline over the vanilla hunger bar (full, three-quarter, half, and quarter steps), rendered in `HUD_PHASE_POST_FOOD` behind `PauseScreen` blur, `InventoryScreen`, `ChatScreen`, and toasts. Hidden in Creative, Spectator, F1, and while riding a living mount with a health bar.
- **HUD exhaustion underlay:** Striped `81x9` exhaustion progress bar rendered in `HUD_PHASE_PRE_FOOD`, strictly behind the vanilla hunger shanks.
- **Held-food hunger and saturation preview:** Smoothly pulsing preview of hunger and saturation restored by the food in your main hand (or off-hand), honoring `canAlwaysEat`, harmful/rotten effects, and `maxHudOverlayFlashAlpha`.
- **Estimated health restored preview:** Smoothly pulsing hearts in `HUD_PHASE_POST_HEALTH` computed from exact Minecraft `26.4.1` `FoodData` fast/slow regeneration math plus `minecraft:regeneration` consume effects (such as Golden Apples). Honors `natural_health_regeneration`, hardcore hearts, absorption rows, and exact `Hud.getGuiTicks()` low-health and zero-saturation icon shake.
- **Server-to-client sync:** Delta-throttled `appleskin:saturation`, `appleskin:exhaustion` (`>= 0.01` delta), and `appleskin:natural_regeneration` S2C packets with strict, fail-closed decoding and graceful client-only fallback when absent on a server.
- **F3 debug screen entry:** Registers `appleskin:food_stats` (`Food Stats`) in `BuiltInClientRegistries.DEBUG_SCREEN_ENTRY` with live `Hunger`, `Saturation`, and `Exhaustion` facts.
- **Native config screen and 22 locales:** Edit all 9 options in-game with `/appleskin` or Mod Menu's Configure button (dark-slate `kit_vanilla` 9-slice panel, square checkboxes, notched slider, hover tooltips, `Reset`/`Cancel`/`Done`). Includes all 22 upstream translations.

## Commands

Client-only (handled locally and never sent to the server):

- `/appleskin` or `/appleskin config`: Open the in-game config screen.
- `/appleskin reload`: Reload `config/appleskin.bcfg`.
- `/appleskin reset`: Reset all options to upstream defaults and save.

## Configuration

Settings live in `<game_dir>/config/appleskin.bcfg`:

| Option | Type | Default | Range |
| --- | --- | --- | --- |
| `showFoodValuesInTooltip` | `bool` | `true` | `true` / `false` |
| `showFoodValuesInTooltipAlways` | `bool` | `true` | `true` / `false` |
| `showSaturationHudOverlay` | `bool` | `true` | `true` / `false` |
| `showFoodValuesHudOverlay` | `bool` | `true` | `true` / `false` |
| `showFoodValuesHudOverlayWhenOffhand` | `bool` | `true` | `true` / `false` |
| `showFoodExhaustionHudUnderlay` | `bool` | `true` | `true` / `false` |
| `showFoodHealthHudOverlay` | `bool` | `true` | `true` / `false` |
| `showVanillaAnimationsOverlay` | `bool` | `true` | `true` / `false` |
| `maxHudOverlayFlashAlpha` | `f32` | `0.65` | `0.0` to `1.0` |

## Capabilities & Requirements

- **Minecraft:** `26.4.1` (standalone vanilla, no other mod loader)
- **Marrow:** `v0.3.10+` (`sdk: "^0.3.10"`, verified on `v0.3.22`)
- **Cross-mod API:** `provides: ["appleskin.api.v1"]` (`has_services: true`) and `appleskin.events.v1` topic (see [api.blood](api.blood) and [PARITY.md](PARITY.md))
- **Capabilities (minimal, no `WorldWrite`, no `Render`, no host caps):** `WorldRead`, `Input`, `Hud`, `Assets`, `Net`, `Save`

## Development

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o appleskin.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-fuse-db> --no-export-content
```

## License

Released under the [Unlicense](LICENSE). Upstream license preserved verbatim in [LICENSE-UPSTREAM](LICENSE-UPSTREAM).
