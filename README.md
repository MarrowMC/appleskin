# AppleSkin (Unofficial Marrow Port)

Unofficial, clean-room [Marrow](https://marrowmc.com) port of [AppleSkin](https://github.com/squeek502/AppleSkin) (`3.0.10`, `26.4-fabric`, commit `8898bc3df4c1df562e1ac0cabad95ec781884a73`) written in Blood for standalone vanilla Minecraft `26.4.1`.

> **Unofficial port:** Not made by, endorsed by, or affiliated with `squeek502`. Original AppleSkin is dedicated to the public domain under the [Unlicense](LICENSE-UPSTREAM). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for full provenance.

## Status

**In progress (blocked on Marrow core primitives; not yet released as `v0.0.1`).**

See [PARITY.md](PARITY.md) for the complete feature-by-feature status matrix.

- **Working live now:**
  - All 9 upstream client config options persisted in `config/appleskin.bcfg`, with live reload and strict validation.
  - Native Minecraft-styled in-game config screen (`/appleskin` or `/appleskin config`), plus `/appleskin reload` and `/appleskin reset`.
  - Server-to-client `SaturationSync` (`appleskin:saturation`) with delta throttling, join/leave/sweep cleanup, and graceful client-only fallback when absent on a server.
  - Strict, fail-closed S2C decoders for all 3 channels (`appleskin:saturation`, `appleskin:exhaustion`, `appleskin:natural_regeneration`), rejecting wrong lengths, `NaN`, infinity, negative values, out-of-range values, and invalid booleans.
  - HUD golden saturation overlay rendered from `appleskin:textures/icons.png` (hidden in Creative, Spectator, F1, dead, open screens, and while riding a living vehicle).
  - All 22 upstream locale files (`assets/appleskin/lang/*.json`) and 3 original PNG textures.
- **Implemented and unit-tested in Blood, awaiting Marrow core hooks/opcodes before live wiring:**
  - Food-value tooltips (`tooltip.blood`): awaits `minecraft:food` / `minecraft:consumable` / `minecraft:tooltip_display` reads, vanilla GUI sprite loading, and `ClientTooltipComponent` injection.
  - HUD exhaustion underlay (`hud.blood`): awaits `FoodData.exhaustionLevel` read and a pre-food HUD render phase so it draws strictly behind vanilla hunger shanks.
  - HUD held-food hunger, saturation, and estimated-health overlays (`food.blood`, `hud.blood`): awaits food/consumable component reads, vanilla GUI sprites, `Hud.getGuiTicks()` / HUD bar anchors, and `PostFood` / `PostHealth` render phases.
  - `ExhaustionSync` and `NaturalRegenerationSync` server reads (`sync.blood`): awaits `FoodData.exhaustionLevel` and `GameRules.NATURAL_HEALTH_REGENERATION` reads.
  - F3 `Food Stats` debug entry (`debug_info.blood`, `appleskin:food_stats`): awaits `BuiltInClientRegistries.DEBUG_SCREEN_ENTRY` support.
  - Exact `ui48` projection on non-divisible viewports (for example `3440x1440` at `guiScale: 3`).

## Configuration

Settings live in `<game_dir>/config/appleskin.bcfg` and can be edited in-game with `/appleskin`:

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

## Capabilities

Minimal, least-privilege declaration in `marrow.blood` (no `WorldWrite`, no `Render`, no privileged host caps):

- `WorldRead`, `Input`, `Hud`, `Assets`, `Net`, `Save`

## Development

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o appleskin.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-fuse-db> --no-export-content
```

## License

Released under the [Unlicense](LICENSE). Upstream license preserved verbatim in [LICENSE-UPSTREAM](LICENSE-UPSTREAM).
