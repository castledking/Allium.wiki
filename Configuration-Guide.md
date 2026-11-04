# Configuration Guide

The primary configuration file for Allium is located at `plugins/Allium/config.yml`.

Changes can be applied live without a server reboot using `/core reload`.

---

## 1. General & Performance

```yaml
preload-classes: true
performance:
  command-refresh:
    cooldown-ticks: 20
    debounce-ticks: 5
    per-player-chunk-max: 64
```

- **`preload-classes`**: When `true`, Allium preloads internal classes during server startup to prevent micro-stutters during initial player gameplay.
- **`performance.command-refresh`**: Optimizes the asynchronous recalculation of command tab completions and permissions when permissions or tags update.

---

## 2. World Generation & Pregen

```yaml
ore-generation:
  enabled: true
  auto-generate: true
  worlds:
    - world
    - world_nether
  jade:
    min-y: -64
    max-y: 32
    vein-size: 8
    veins-per-chunk: 4

pregen:
  chunks-per-tick: 5
  delay-ticks: 1
  generate-ores: true
```

- **`ore-generation`**: Enables custom underground ore veins (such as Jade for CraftEngine).
- **`pregen`**: Settings for `/pregen` world generation. Configures chunks generated per server tick to balance generation speed against TPS impact.

---

## 3. Security, Anti-Bot & Maintenance

```yaml
anti-bot:
  commands-to-punish:
    - "/op"
    - "/stop"
  punishment-command: "ban %player% Malicious bot behavior"

maintenance:
  bypass:
    - "069a79f4-44e9-4726-a5be-fca90e38aaf5" # UUIDs that bypass maintenance
```

- **`anti-bot`**: Automatically executes punishments when suspicious or unauthorized accounts attempt restricted commands immediately upon joining.
- **`maintenance`**: List of administrative player UUIDs permitted to log in when `/maintenance` mode is active.

---

## 4. Chat Formatting & Appearance

```yaml
enable-chat-formatting: true
block-unicode: true

chat-format:
  default: "<gray>%player_name%<dark_gray>: <white>%message%"
  groups:
    admin: "<red>[Admin] <yellow>%player_name%<dark_gray>: <white>%message%"

chat-hover:
  delete-hover-mode: true
  groups:
    default:
      hover: "<gray>Click to send a private message"
      click-action: "SUGGEST_COMMAND"
      click-value: "/msg %player_name% "

join-and-quit-messages:
  join: "<green>+ <gray>%player_name%"
  quit: "<red>- <gray>%player_name%"
  broadcast-scope: "ALL" # Options: ALL, WORLD, CHANNEL
```

- **`enable-chat-formatting`**: Enables Allium's MiniMessage chat formatting pipeline.
- **`block-unicode`**: Blocks unusual Unicode characters to prevent chat clutter and spoofing.
- **`chat-hover.delete-hover-mode`**: Adds staff hover controls to chat lines, allowing one-click deletion via `/deletemsg`.

---

## 5. Live Sign Placeholders

```yaml
signs:
  placeholders:
    live: true          # Dynamically updates placeholders per viewing player
    refresh-ticks: 20   # Refresh check frequency (in ticks)
    range: 64           # Maximum block radius for live resolution
```

- **`live`**: When enabled, signs containing PlaceholderAPI placeholders (e.g. `%server_online%` or `%player_name%`) are transformed at the packet level per player.
- **`refresh-ticks`**: Period at which nearby sign values are re-evaluated.
- **`range`**: Distance threshold beyond which signs retain their last calculated visual state.

---

## 6. Server Auto-Restarts

```yaml
auto-restart:
  enabled: true
  times:
    - "04:00"
    - "16:00"
  pre-commands:
    - "save-all"
  command-delay: 10
  countdown-times:
    - 60
    - 30
    - 10
    - 5
    - 3
    - 2
    - 1
```

- **`times`**: 24-hour UTC/local wall-clock restart times.
- **`pre-commands`**: Administrative console commands executed prior to stopping the server.
- **`countdown-times`**: Warning intervals (in seconds) broadcasted to the entire server.

---

## 7. Party Manager & Vanish Mechanics

```yaml
party-manager:
  party-locator-bar: true
  show-non-party-members-radius: 48
  locator-packet-filtering: true
  sync-with-mcmmo: false
```

- **`show-non-party-members-radius`**: Players farther than this block radius are automatically hidden from each other's client via PacketEvents, simulating proximity fog while preserving party member visibility.
- **`party-locator-bar`**: Enables the dynamic compass bar indicating distances and directions to party members.

---

## 8. Economy & Balances

```yaml
economy:
  currency-symbol: "$"
  starting-balance: 100.00
  allow-negative-balance: false
  decimal-places: 2
  symbol-before-amount: true
```

- Full Vault-compatible economy implementation.
- Handles floating-point currency calculations with configurable decimal precision.

---

## 9. Inventory Restore & Retention

```yaml
restore:
  snapshot-retention-days: 30
```

- **`snapshot-retention-days`**: Lifespan of database inventory snapshots before automatic pruning. Defaults to 30 days (or 5 days depending on server deployment). Set to `0` or negative to retain snapshots indefinitely.
- Automated cleanup runs during server startup and once daily.
- Administrators can trigger immediate pruning with `/core purge restoresnapshots`.

---

## 10. Gameplay & Mechanics

```yaml
creeper-explosion-regen-speed: 5 # Ticks per block restored after creeper explosions
allow-unsafe-enchants: false     # Allow enchanting past vanilla max levels

home:
  delay: 3                       # Teleport warmup in seconds
  cooldown: 5                    # Cooldown between /home uses
  show-location: true
  spawn-if-no-home: true

teleport:
  delay: 3
  cooldown: 10
  expire: 60                     # Teleport request expiration in seconds
  tppet-radius: 16               # Search radius to pull pets along on teleport

handcuffs:
  commands-on-quit:
    - "broadcast <red>%player% logged out while handcuffed!"
```
