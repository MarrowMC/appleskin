# Changelog

All notable changes to this unofficial Marrow port of AppleSkin are documented here.

## Unreleased

Not yet tagged (`v0.0.1` is held until all `blocked:*` rows in `PARITY.md` are resolved in Marrow core and verified live on Minecraft `26.4.1`).

### Highlights

- Clean-room Blood implementation of AppleSkin `3.0.10` (`26.4-fabric`, `8898bc3df4c1df562e1ac0cabad95ec781884a73`) targeting standalone Minecraft `26.4.1`.
- Live-wired config persistence (`config/appleskin.bcfg`), native `/appleskin` config screen, `SaturationSync` S2C networking, strict S2C decoders for all 3 channels, and HUD saturation overlay.
- Unit-tested pure-Blood food regeneration math, JDK 25-matched `LegacyRandomSource` PRNG bar offsets, HUD overlay/underlay planners, tooltip layout/outline/overflow planner, and F3 `Food Stats` formatter.
