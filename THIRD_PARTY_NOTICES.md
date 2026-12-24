# Third-Party Notices

This repository is an **unofficial, clean-room Marrow port** of **AppleSkin**
for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by,
sponsored by, or affiliated with `squeek502` or Mojang/Microsoft.

## Upstream Provenance

- **Project:** AppleSkin
- **Author:** `squeek502` (Ryan Liptak) and AppleSkin contributors
- **Repository:** `https://github.com/squeek502/AppleSkin`
- **Pinned branch:** `26.4-fabric`
- **Upstream version:** `3.0.10` (`minecraft_version = 26.4`)
- **Pinned commit SHA:** `8898bc3df4c1df562e1ac0cabad95ec781884a73` (2026-12-15)
- **License:** `Unlicense` (public domain dedication; preserved verbatim in `LICENSE-UPSTREAM`)
- **License blob SHA (`HEAD:LICENSE`):** `cf1ab25da0349f84a3fdd40032f0ce99db813b8b`
- **Metadata check:** `resources/fabric.mod.json` declares `"license": "Unlicense"` and `"authors": ["squeek502"]`.
- **Nested license audit:** Recursively inspected all files under `java/` and `resources/` at the pinned commit. Zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, `README*`, or non-permissive asset files exist.

## Imported Upstream Static Assets (25 files, Unlicense)

- `assets/appleskin/appleskin.png` (`64x64`, 420 B, original mod icon)
- `assets/appleskin/textures/icons.png` (`256x256`, 480 B, original saturation outline, exhaustion strip, and tooltip saturation sprites)
- `assets/appleskin/textures/gui/sprites/tooltip_hunger_outline.png` (`9x9`, 106 B, original tooltip hunger outline mask)
- `assets/appleskin/lang/*.json` (22 locale files: `cs_cz`, `de_de`, `en_us`, `es_ar`, `es_cl`, `es_ec`, `es_es`, `es_mx`, `es_uy`, `es_ve`, `fr_fr`, `hy_am`, `ja_jp`, `ko_kr`, `pl_pl`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `vi_vn`, `zh_cn`, `zh_tw`)

## Exclusions and Clean-Room Scope

- **Zero upstream Java code, Gradle wrappers, scripts, or binaries copied or executed.** All `.blood` source files are clean-room implementations written from scratch for Marrow.
- **Zero Mojang assets bundled.** Vanilla hunger shank and heart sprites (`minecraft:hud/food_*`, `minecraft:hud/heart/*`) are referenced strictly by identifier so Marrow loads them from the player's own Minecraft `26.4.1` installation and active resource packs.
- **Zero third-party loader or library dependencies.** `fabric-api`, `cloth-config`, `modmenu`, `configured`, `jankson`, `mixin`, `rei`, and `jei` are not imported or bundled.
