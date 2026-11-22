# Official Addons

Allium v1.0.0 moves specialized gameplay features into modular official addons built against Allium's versioned Addon API (`1.6.0`).

---

## Installing Addons

1. Place `Allium-1.0.0.jar` in your server's top-level `plugins/` folder.
2. Place any desired addon jars inside **`plugins/Allium/addons/`**:
   - `Addon-Crops-1.0.0.jar`
   - `Addon-Curios-1.0.0.jar`
   - `Addon-Ores-1.0.0.jar`
   - `Addon-PartyLocator-1.0.0.jar`
   - `Addon-SpawnerCraft-1.0.0.jar`
3. Restart the server. Allium automatically discovers, validates API compatibility, enables each addon, and merges addon resource packs when `resource-pack.owner` is `standalone` or `rpm-export`.

> [!NOTE]
> Addon jars must stay in `plugins/Allium/addons/`, **not** directly in `plugins/`. Each addon still stores its own configuration under `plugins/<AddonName>/config.yml`.

---

## Addon Summary

### Crops (`Addon-Crops-1.0.0.jar`)
- Custom crops rendered with display entities, growth stages, weighted harvest qualities, fertilizers, sprinklers, and the Kitchen baking/pie station.
- Config: `plugins/Crops/config.yml`, `crops.yml`, `fertilizers.yml`, `sprinklers.yml`, `kitchen.yml`, `items.yml`, `recipes.yml`, `prices.yml`.
- Jade integration: clean color-free overlays with `crop-model-in-jade: false` (default shows seed item icon like vanilla wheat; set `true` to show the stage crop model).

### Curios (`Addon-Curios-1.0.0.jar`)
- Mob trading cards across 5 rarity tiers (`SIMPLE`, `ELITE`, `ULTIMATE`, `LEGENDARY`, `FABLED`), XP leveling, escalating economy bonus-slot rolls, mob morphing, `/frame` displays, 7-slot Relics equipment menu (`/curios` / `/relics`), and chat hover frames.
- Config: `plugins/Curios/config.yml`.

### Ores (`Addon-Ores-1.0.0.jar`)
- Deterministic CraftEngine custom ore generation (Salt, Silver, Galena stone & deepslate veins with elevation rules), asynchronous `/pregen` chunk pregenerator, and zero-scale PacketEvents Jade ore HUD overlays.
- Config: `plugins/Ores/config.yml` (automatically migrates `ore-generation` and `pregen` sections from `plugins/Allium/config.legacy.yml` on first start).

### PartyLocator (`Addon-PartyLocator-1.0.0.jar`)
- `/party` group management and vanilla 1.21.6+ locator bar integration (`/locatorbar`), respecting vanish and hide states via Allium API `1.5+`.
- Config: `plugins/PartyLocator/config.yml` (automatically migrates `party` and `locator-bar` settings from `plugins/Allium/config.legacy.yml` on first start).

### SpawnerCraft (`Addon-SpawnerCraft-1.0.0.jar`)
- 208+ signed mob head drops across 89 mob families, Spawner Changers, and an interactive multi-recipe slideshow GUI (Spawner, Plushie, and Curios Card recipes).
- Config: `plugins/SpawnerCraft/config.yml`, `spawner_changer.yml`.
