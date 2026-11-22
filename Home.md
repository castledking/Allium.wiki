# Welcome to the Allium Wiki

**Allium v1.0.0** is a modular survival and server-essentials plugin for **Spigot, Paper, Purpur, and Folia (`1.20` – `26.x`, Java 17+)**, paired with an official addon ecosystem installed in `plugins/Allium/addons/`.

---

## Architecture Overview

- **Allium Core (`Allium-1.0.0.jar`)**: Essentials commands, journaled SQLite/MySQL economy with Vault support, interactive signs, chat & hover formatting, offline mail & gifts, moderation & Discord feeds, ModGuard client detection, inventory snapshot restoration, command hiding, regenerating explosions, signed privileged tools, resource pack delivery, and legacy/Essentials importers.
- **Official Addons (`plugins/Allium/addons/`)**: Self-contained Bukkit plugins managed by Allium's versioned Addon API (`1.6.0`), with automatic resource pack merging:
  - **`Addon-Crops-1.0.0.jar`** — Custom crops, fertilizers, sprinklers, kitchen baking & pies, and Jade overlays.
  - **`Addon-Curios-1.0.0.jar`** — Trading cards, relics, textured menus, quality rolls, morphs, and chat hover frames.
  - **`Addon-Ores-1.0.0.jar`** — Deterministic CraftEngine custom ore generation, `/pregen`, and Jade overlays.
  - **`Addon-PartyLocator-1.0.0.jar`** — `/party` groups and vanilla 1.21.6+ locator bar integration.
  - **`Addon-SpawnerCraft-1.0.0.jar`** — Mob head drops, spawner changers, and interactive recipe slideshow guides.

---

## Requirements & Compatibility

- **Server**: Spigot, Paper, Purpur, or Folia `1.20` through `26.x`.
- **Java**: Java 17+ (Java 21+ on Paper `1.20.5+` or when using Java 21 item providers).
- **Optional Integrations**:
  - **Vault** — Exposes Allium's journaled economy to third-party plugins.
  - **LuckPerms** — Group prefixes/suffixes, per-group chat formats/hovers, alt groups, and creative flags.
  - **PlaceholderAPI** — Full `%allium_*%` placeholder expansion across chat, menus, and custom text.
  - **PacketEvents** — Required for ModGuard sign translation probes, chat deletion resync, Jade overlays, and locator bar packets.
  - **DiscordSRV / Webhooks** — Moderation, report, escalation, and auto-restart feeds.
  - **Nexo / CraftEngine / Oraxen** — Custom item provider integration and custom ore blocks.
  - **GriefPrevention / GriefPrevention3D** — Protection checks for tools, Mob Disarmer, Lazy Axe, and Claim Handcuffs.
  - **ResourcePackManager** — Optional `rpm-export` resource pack mixing (or use Allium's built-in standalone self-host server).

---

## Installation

1. Drop `Allium-1.0.0.jar` into your server's `plugins/` folder.
2. Drop any desired `Addon-<Name>-1.0.0.jar` files into `plugins/Allium/addons/` (do **not** put addon jars directly in `plugins/`).
3. Start the server. If upgrading from legacy Allium (`0.x`), first-boot migration automatically carries your settings into the new config layout and backs up the old file to `plugins/Allium/config.legacy.yml`.
4. If migrating from Essentials/EssentialsX, keep `plugins/Essentials/` present and run `/allium import essentials` for a read-only dry run before applying.

---

## Documentation Index

| Page | Description |
| --- | --- |
| **[Configuration Guide](Configuration-Guide)** | `config.yml`, `modguard.yml`, `hide.yml`, `autorestart.yml`, `explosions.yml`, `rtp.yml`, `worth.yml`, `kits/`, and `tools/`. |
| **[Commands & Permissions](Commands-and-Permissions)** | Command reference, aliases, and permission nodes. |
| **[Economy & Mail](Economy-and-Mail)** | Journaled ledger, Vault, taxes, cheques, `/worth` & `/sell`, and offline mail/gifts. |
| **[Interactive Signs](Live-Signs)** | All 22 sign types, short prices (`$1K`, `$1.5M`), paid signs, and Essentials sign adoption. |
| **[Chat, Moderation & ModGuard](Chat-and-Moderation)** | Chat formatting, per-group formats, message deletion, discipline, Discord feeds, and ModGuard. |
| **[Custom Items & Tools](Custom-Items-and-Mechanics)** | Item library (`/give`), signed tools (`Mob Disarmer`, `Phantom Obliterator`, `Lazy Axe`, `Handcuffs`), and PowerTools. |
| **[Inventory Restore](Inventory-Restore)** | `/restore` snapshots, GUI editor, manual saves, and retention pruning. |
| **[Admin, Importers & Maintenance](Administration-and-Maintenance)** | `/allium reload`, legacy & Essentials importers, auto-restarts, command hiding, explosions, and alt detection. |
| **[Official Addons](Official-Addons)** | Installing and configuring Crops, Curios, Ores, PartyLocator, and SpawnerCraft. |
| **[PlaceholderAPI Reference](PlaceholderAPI-Reference)** | `%allium_*%` placeholders for economy, playtime, chat, and flight. |
