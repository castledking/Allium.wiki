# Welcome to the Allium Wiki

**Allium** is an all-in-one high-performance core engine and feature suite built specifically for modern **Paper 1.21.8+** and **Folia** Minecraft servers.

It provides a unified, production-grade foundation encompassing essential server utilities, advanced communication systems, packet-level visual innovations, persistent data backups, and deeply integrated gameplay mechanics.

---

## Key Modules & Features

```
                                      ┌─────────────────────────────────────────┐
                                      │              Allium Core                │
                                      └────────────────────┬────────────────────┘
                      ┌────────────────────┬───────────────┴───────────────┬────────────────────┐
                      ▼                    ▼                               ▼                    ▼
             ┌─────────────────┐  ┌─────────────────┐             ┌─────────────────┐  ┌─────────────────┐
             │ Gameplay Engine │  │ Communication   │             │ World & Visuals │  │ Server Admin    │
             ├─────────────────┤  ├─────────────────┤             ├─────────────────┤  ├─────────────────┤
             │ • Trading Cards │  │ • MiniMessage   │             │ • Live Signs    │  │ • /restore GUI  │
             │ • Harvest Crops │  │ • Chat Channels │             │ • Locator Bar   │  │ • Maintenance   │
             │ • Reliques Equips│ │ • Chat Deletion │             │ • Spawner Over- │  │ • Auto-Restart  │
             │ • Custom Items  │  │ • DiscordSRV    │             │   lays / Models │  │ • Alt Exempt    │
             │ • Tree Axe      │  │ • Chat Filters  │             │ • Custom Ores   │  │ • Pregen Engine │
             └─────────────────┘  └─────────────────┘             └─────────────────┘  └─────────────────┘
```

### 1. Essential Utilities & Administration
- **Complete Command Suite**: Over 100 commands replacing legacy essentials (teleportation, homes, warps, economy, player controls, inventory inspections, notes, and maintenance).
- **Inventory Restore System (`/restore`)**: Full player inventory and ender chest snapshotting across deaths, logins, teleports, and manual captures. Features an interactive inventory manipulation GUI and automated retention pruning.
- **Server Maintenance & Alt Exemptions**: Maintenance mode with whitelist overrides and multi-account exemptions.
- **Automated Restarts**: Cron-like and interval scheduled restarts with player vote integration (`/voterestart`) and countdown broadcasts.

### 2. High-Fidelity Communication & Moderation
- **Adventure & MiniMessage**: Native support for RGB hex colors, animated phase gradients (`#phase-mm-g#`), prismatic color palettes, and granular permission nodes.
- **Modular Chat Protection**: Pluggable modules for anti-flood, anti-spam, cap limiting, link blocking, relog throttles, grammar correction, and unicode filtering.
- **Real-Time Message Deletion (`/deletemsg`)**: Packet-level message identity tracking that cleanly evicts deleted messages from client scrollback buffers without visual artifacts.
- **Multi-Channel Chat**: Default, Local, Global, and Staff channels with DiscordSRV synchronization.

### 3. Dynamic Visuals & Packet Innovations
- **Live Sign Placeholders**: World signs dynamically render per-player PlaceholderAPI placeholders at the packet level without altering the world block state or triggering chunk resends.
- **Party Manager & Locator Bar**: Folia-safe distance-based player vanishing paired with a custom compass navigation bossbar/actionbar.
- **Spawner Overlays**: Custom visual 3D models for spawners rendered as pure display entities.

### 4. Custom Gameplay & Progression
- **Trading Cards Module**: Mob card drops across 5 rarity tiers, leveling via gameplay (kills, fishing, jobs, quests), scalable signature & bonus abilities, card frames (`/frame`), and mob morphing (`/morph`).
- **Harvest Agriculture**: Custom crops rendered as display entities with weighted growth rolls (normal, golden, gigantic), soil hydration, fertilizers, sprinkler networks, and a cooking kitchen station.
- **Native Reliques System**: Seven-slot custom equipment UI (charm, head, chest, belt, ring, card) with automated resource pack delivery (RSPM) and attribute application.
- **Custom Items Engine**: Lossless YAML snapshotting of custom items, supporting ItemTag flags, ItemEdit components, and custom tools like the Tree Axe and Spawner Type Changer.

---

## Server Compatibility & Requirements

> [!IMPORTANT]
> **Server Platform Requirements:**
> - **Paper 1.21.8+** through **26.x**, or **Folia**.
> - **Adventure API 4.18+**: Required for modern component serialization and shadow color controls.
> - **PacketEvents**: Required for packet-level live sign updates, locator packet filtering, and chat deletion tracking.
> - **PlaceholderAPI**: Strongly recommended for full variable resolution across chat, signs, menus, and the locator bar.

---

## Documentation Index

Explore the detailed documentation pages using the links below or through the persistent navigation sidebar:

| Page | Description |
|---|---|
| **[Commands & Permissions](Commands-and-Permissions)** | Complete reference of all 100+ commands, aliases, subcommands, and permission nodes. |
| **[PlaceholderAPI Reference](PlaceholderAPI-Reference)** | Exhaustive documentation of all `%allium_*%` placeholders and formatting parameters. |
| **[Configuration Guide](Configuration-Guide)** | Section-by-section breakdown of `config.yml` settings, performance flags, and defaults. |
| **[Chat & Moderation](Chat-and-Moderation)** | MiniMessage colors, chat channels, moderation modules, DiscordSRV bridge, and message deletion. |
| **[Live Sign Placeholders](Live-Signs)** | Dynamic per-player sign rendering via packet rewriting and caching. |
| **[Trading Cards System](Trading-Cards)** | Mob cards, rarity tiers, XP leveling, boost abilities, menus, morphs, and frames. |
| **[Harvest Agriculture](Harvest-Agriculture)** | Custom crops, display entity rendering, growth rolls, fertilizers, sprinklers, and cooking. |
| **[Reliques Equipment](Reliques-Equipment)** | 7-slot equipment GUI, slot rules, item attributes, and resource pack pipeline. |
| **[Inventory Restore Snapshots](Inventory-Restore)** | `/restore` engine, GUI session editor, manual snapshots, persistence, and pruning. |
| **[Custom Items & Mechanics](Custom-Items-and-Mechanics)** | Item storage (`/core item`), Tree Axe, Spawnercraft, Cheques, Vouchers, and Flight. |
| **[Party & Locator Bar](Party-and-Locator-Bar)** | Proximity vanishing, party tracking, Folia regional safety, and locator compass. |
| **[Server Admin & Maintenance](Administration-and-Maintenance)** | Maintenance mode, auto-restarts, vote restarts, chunk pregeneration, and reload handling. |
