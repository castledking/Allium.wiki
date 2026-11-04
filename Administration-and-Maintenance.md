# Server Administration and Maintenance

Allium provides a resilient administrative toolkit built for high-uptime production networks, featuring maintenance locks, automated restart schedulers, world pre-generation, and reload-safe persistence.

---

## 1. Server Maintenance Mode (`/maintenance`)

When performing server updates, migrations, or testing, administrators can lock the server with `/maintenance`:
- `/maintenance on` / `/maintenance off` — Toggles maintenance state.
- **Whitelisted UUIDs**: Specific administrator UUIDs can be hardcoded in `config.yml` under `maintenance.bypass` to ensure staff can always enter even if permission plugins are offline.
- **Alt Exemptions (`/altexempt`)**: Manage accounts exempted from IP or alt-account restrictions:
  - `/altexempt add <player>`
  - `/altexempt remove <player>`
  - `/altexempt list`

---

## 2. Automated & Vote Restarts

Managing server memory and performance is effortless with Allium's restart scheduler:

### Scheduled Restarts (`/autorestart` or `/ar`)
Configured in `config.yml` under `auto-restart`:
- **Fixed Wall-Clock Times**: Run restarts at specific UTC/local times (e.g. `04:00`, `16:00`).
- **Pre-Commands**: Automatically executes commands like `save-all` prior to stopping.
- **Countdown Broadcasts**: Emits warning messages at configured intervals (e.g. 60s, 30s, 10s, 5s.. 1s).

### Player Vote Restarts (`/voterestart`)
Allows players to democratically initiate a server restart during off-peak hours if TPS drops:
- Players initiate or support a vote with `/voterestart yes`.
- Configurable vote thresholds and cooldowns prevent abuse.

---

## 3. World Pre-generation (`/pregen`)

Pregenerating chunks before launching a world prevents terrain generation lag spikes during exploration:
- `/pregen start <radius> [world]` — Begins pregenerating chunks outward from world spawn.
- `/pregen pause` / `/pregen resume` — Pauses or resumes the active pregen task.
- `/pregen cancel` — Stops the pregen task.
- **Rate-Limiting**: Configured in `config.yml` under `pregen.chunks-per-tick` and `delay-ticks` to guarantee zero TPS drops for active players.
- **Custom Ore Injection**: Integrates with Allium's custom ore generator to populate custom veins during the pregeneration cycle.

---

## 4. Runtime Plugin Reloads (`/core reload`)

Standard `/reload` commands in Bukkit are notorious for corrupting memory and breaking plugins. Allium is engineered to safely handle `/core reload` without dropping runtime state:
- **Timed Flight (TempFly)**: Balances of remaining flight time are safely checkpointed and resumed across reloads without resetting connected players to zero.
- **Teleport Toggles**: Player `/tptoggle` preferences are persisted and reloaded from storage.
- **Vanish States**: Vanished players remain properly concealed throughout the reload.
- **Inventory Snapshots**: Asynchronous snapshot workers are flushed and synchronized with the database pool before any reload or shutdown.
