# Configuration Guide

Allium separates its configuration by concern under `plugins/Allium/` so each system stays easy to edit and reload with `/allium reload`.

---

## Configuration Files

| File | Purpose |
| --- | --- |
| `plugins/Allium/config.yml` | Core modules, database (SQLite/MySQL/MariaDB), economy, travel, teleport, mail, kits, signs, chat, moderation, info, resource pack delivery, creative manager, restore, and restraints. |
| `plugins/Allium/modguard.yml` | ModGuard client-modification detection rules, channels, brand patterns, Lunar/Forge checks, and sign translation probe settings. |
| `plugins/Allium/hide.yml` | Command execution and tab-completion hiding per group. |
| `plugins/Allium/autorestart.yml` | Scheduled restart times, timezone, pre-commands, countdowns, and Discord warnings. |
| `plugins/Allium/explosions.yml` | Regenerating explosions (`creeper`, `ghast-fireball`, `/antioch`, `/fireball`, `/explode`, etc.) and pacing. |
| `plugins/Allium/rtp.yml` | Random teleport (`/rtp` / `/settpr`) named locations, world bounds, and search retries. |
| `plugins/Allium/worth.yml` | `/worth` and `/sell` item prices and multiplier tiers. |
| `plugins/Allium/kits/*.yml` | One YAML file per kit (`starter.yml`, etc.), with optional cooldowns, one-time flags, and economy costs. |
| `plugins/Allium/tools/*.yml` | Signed tool definitions (`mob_disarmer.yml`, `phantom_obliterator.yml`, `lazy_axe.yml`, `handcuffs.yml`, `claim_handcuffs.yml`, custom powertools). |
| `plugins/Allium/lang/*.yml` | Localized messages and `[sound]` triggers (`en_US.yml`, `es_ES.yml`). |
| `plugins/Allium/motd.txt`, `rules.txt`, `info.txt`, `custom.txt`, `broadcasts.txt` | Custom text pages and scheduled chat broadcasts. |

---

## Modules Toggle (`config.yml`)

Every major module can be toggled independently under `modules:` in `plugins/Allium/config.yml`:

```yaml
modules:
  preferences: true
  messaging: true
  moderation: true
  info: true
  mail: true
  teleport: true
  travel: true
  economy: true
  essentials: true
  tools: true
  items: true
  kits: true
  signs: true
  chat: true
  hide: true
  creative: true
  alts: true
  restore: true
  rtp: true
  worth: true
  explosions: true
  modguard: true
```

---

## Chat Formatting & Per-Group Formats

```yaml
enable-chat-formatting: true
chat-format:
  default: '<prefix><display_name>&f: <message>'
  # Per-group chat formats (matched against the player's primary group).
  # Replace 'groups: {}' with 'groups:' and uncomment entries to customize per group:
  #   owner: '&c[Owner] <prefix><display_name>&f: <message>'
  #   admin: '&4[Admin] <prefix><display_name>&f: <message>'
  #   default: '<prefix><display_name>&7: <message>'
  groups: {}
```

- Supports legacy `&` color codes, `&#RRGGBB` hex colors, and MiniMessage tags.
- `chat-hover` configures per-group hover tooltips, click actions, and staff deletion hover controls (`delete-hover-mode: prefix | name | suffix | none`).

---

## Signs Configuration

```yaml
enabledSigns:
  #- color
  #- balance
  #- warp
  #- kit
  #- mail
  #- heal
  #- repair
  #- disposal
  #- info
  #- workbench
  #- anvil
  #- cartography
  #- grindstone
  #- loom
  #- smithing
  #- gamemode
  #- time
  #- weather
  #- randomteleport
  #- free
  #- enchant
  #- spawnmob

# Format sign prices >= $1,000 in short form ($1K, $1.1K, $1.5M). Set false for full commas ($1,000).
sign-short-prices: true

# Automatically convert legacy Essentials dark-blue [Type] signs into Allium signs on chunk load or click.
adopt-essentials-signs: false
```

---

## Resource Pack Delivery

```yaml
resource-pack:
  owner: none          # none | standalone | rpm-export
  pack-file: ""        # Optional custom pack zip relative to plugins/Allium/
  standalone:
    url: ""
    verify-hosted-file: true
    self-host:
      enabled: false
      host: "0.0.0.0"
      port: 8080
      public-url: ""
```

- When `owner: standalone` + `self-host.enabled: true` is set, Allium automatically merges official addon packs (Crops, Curios, SpawnerCraft) into `allium-core-pack.zip` and serves it directly over HTTP.
- When `owner: rpm-export` is set, Allium exports the merged pack into ResourcePackManager's mixer directory before RPM loads.

---

## Legacy Config Migration

When upgrading from legacy Allium (`0.x`), Allium automatically:
1. Backs up your existing `config.yml` to `plugins/Allium/config.legacy.yml`.
2. Migrates all compatible settings into the v1.0.0 `config.yml`, `modguard.yml`, `autorestart.yml`, and `explosions.yml`.
3. Hands addon-specific sections (`ore-generation`/`pregen` -> `plugins/Ores/config.yml`, `party`/`locator-bar` -> `plugins/PartyLocator/config.yml`) to their respective addons on first start.
4. Writes full migration reports to `plugins/Allium/import/config-migration.txt` and `plugins/Allium/import/modguard-migration.txt`.
