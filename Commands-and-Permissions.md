# Commands and Permissions

Allium features a comprehensive, modern command suite designed to replace legacy Essentials plugins while adding native Folia compatibility, deep item metadata preservation, and modular sub-systems.

> [!TIP]
> Most commands support rich tab completion, permission-aware suggestions, and descriptive feedback formatted with Adventure MiniMessage.

---

## Command Index by Category

### Core & Administration

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/core` | `/allium` | Core plugin command. Subcommands: reload, debug, voucher, etc. | *None (Public / Subcommand-gated)* |
| `/gc` | `/uptime` | Displays server details | `allium.gc` |
| `/itemdb` | - | Shows item/block info | `allium.itemdb` |
| `/pregen` | - | Pre-generate chunks with configured CraftEngine ores | `allium.pregen` |
| `/altexempt` | - | Manage alt exemptions | `allium.altexempt` |
| `/maintenance` | - | Toggle maintenance mode | `allium.admin` |
| `/autorestart` | - | Schedule or manage server auto-restarts | `allium.autorestart.help` |
| `/ar` | - | Schedule or manage server auto-restarts (alias) | `allium.autorestart.help` |
| `/voterestart` | - | Vote to restart the server | `allium.autorestart.vote.yes` |
| `/withertoggle` | - | Toggle Wither spawning | `allium.withertoggle` |
| `/redeem` | `/claimrank` | Allows eligible players to redeem a rank and rewards. | *None (Public / Subcommand-gated)* |

### Teleportation & Warps

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/tp` | `/tpo`, `/teleport` | Teleport to a player or location | `allium.tp` |
| `/tpa` | - | Request to teleport to a player | `allium.tpa` |
| `/tpahere` | - | Request a player to teleport to you | `allium.tpahere` |
| `/tphere` | `/s`, `/here` | Bring players, mobs or your selection to your location | `allium.tphere` |
| `/there` | `/tpthere` | Send your selection, or yourself, to the block you are looking at | `allium.tpthere` |
| `/tpcancel` | `/tpacancel` | Cancel a teleport request | `allium.tpa` |
| `/tpaccept` | `/tpyes` | Accept a teleport request | `allium.tpa` |
| `/tpdeny` | `/tpno` | Deny a teleport request | `allium.tpa` |
| `/tptoggle` | - | Toggle teleport requests | `allium.tptoggle` |
| `/back` | - | Go back to your previous or death location | `allium.back` |
| `/top` | - | Teleport to the highest block | `allium.top` |
| `/bottom` | - | Teleport to the lowest block | `allium.bottom` |
| `/tppos` | - | Teleport to specific coordinates | `allium.tppos` |
| `/tppet` | - | Teleport your pets | `allium.tppet` |
| `/tpmob` | `/tpentity`, `/tpent`, `/teleportmob`, `/tpm`, `/tpe` | Teleport your mobs | `allium.tpmob` |
| `/spawn` | `/setspawn` | Teleports you to spawn | *None (Public / Subcommand-gated)* |
| `/otp` | `/offlinetp`, `/tpoffline` | Teleport to a player's last known location | `allium.tp.offline` |
| `/warp` | `/warps` | Teleport to a warp or list available warps | `allium.warp` |
| `/setwarp` | - | Create a new warp at your current location | `allium.setwarp` |
| `/delwarp` | - | Delete an existing warp | `allium.delwarp` |
| `/warpinfo` | - | Display information about a warp | `allium.warpinfo` |

### Homes System

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/home` | - | Teleports you to your home | `allium.home` |
| `/homes` | - | Lists your homes | `allium.homes` |
| `/sethome` | - | Sets a home | `allium.sethome` |
| `/delhome` | `/removehome` | Deletes a home | `allium.delhome` |

### Economy & Banking

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/balance` | `/bal` | Check your balance or another player's balance | `allium.balance` |
| `/money` | - | Admin command to manage player balances | `allium.money` |
| `/pay` | - | Pay another player | `allium.pay` |
| `/baltop` | - | View the richest players | `allium.baltop` |
| `/cheque` | - | Write a cheque for yourself or another player | `allium.cheque` |
| `/xpbottle` | - | Create XP bottle (amount or amountL); [player] allows range with .other | `allium.xpbottle` |
| `/voucher` | - | Give vouchers, list, or reload config | `allium.voucher.give` |

### Inventory & Restore

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/restore` | - | Restore a previous inventory | `allium.restore` |
| `/invsee` | - | View and edit another player's inventory | `allium.invsee` |
| `/enderchest` | `/ec`, `/ender`, `/echest` | Open a player's ender chest | `allium.enderchest` |
| `/trash` | `/dispose`, `/disposal` | Opens a disposal inventory that deletes items on close | `allium.dispose` |

### Player Controls & Utility

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/fly` | - | Toggle flight | *None (Public / Subcommand-gated)* |
| `/toggleslowfall` | `/slowfalltoggle`, `/toggleslowfalling` | Toggle slow fall protection when losing flight | `allium.fly` |
| `/god` | - | Toggle god mode | `allium.god` |
| `/pvp` | - | Toggle PvP on or off | `allium.pvp` |
| `/heal` | - | Heal players | `allium.heal` |
| `/feed` | - | Feed players | `allium.feed` |
| `/nv` | - | Toggle night vision | `allium.nv` |
| `/glow` | - | Set a player's glow color using scoreboard teams | `allium.glow` |
| `/speed` | - | Set walking or flying speed | `allium.speed` |
| `/gamemode` | `/gm`, `/gmc`, `/gms`, `/gma`, `/gmsp`, `/survival`, `/creative`, `/adventure`, `/spectator` | Change gamemode | `allium.gamemode` |
| `/ping` | - | Check your ping or another player's ping | `allium.ping` |
| `/whois` | - | Displays detailed information about a player. | `allium.whois` |
| `/seen` | `/alts` | Shows information about a player including their last seen time and location | `allium.seen` |
| `/time` | - | Manipulate or view the time | `allium.time` |
| `/day` | - | Set the time to day | `allium.time` |
| `/night` | - | Set the time to night | `allium.time` |

### Communication & Moderation

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/msg` | `/tell`, `/w`, `/whisper`, `/pm`, `/message`, `/m`, `/t` | Send a private message to player | *None (Public / Subcommand-gated)* |
| `/reply` | `/r` | Reply to the last message received | *None (Public / Subcommand-gated)* |
| `/mail` | - | Send or read offline messages | *None (Public / Subcommand-gated)* |
| `/spy` | - | Spy on private messages | *None (Public / Subcommand-gated)* |
| `/channel` | `/ch` | View or join Allium chat channels | `allium.channel` |
| `/local` | - | Switch your write channel to the default channel | `allium.channel.join` |
| `/l` | - | Switch your write channel to the default channel | `allium.channel.join` |
| `/global` | - | Switch your write channel to the default channel | `allium.channel.join` |
| `/g` | - | Switch your write channel to the default channel | `allium.channel.join` |
| `/staffchat` | - | Toggle the Allium staff chat write channel | `allium.staffchat` |
| `/a` | - | Toggle the Allium staff chat write channel | `allium.staffchat` |
| `/deletemsg` | `/delmsg` | Deletes a message | `allium.deletemsg` |
| `/handcuffs` | - | Manage player restraints - toggle handcuffs for self or give to others | `allium.handcuffs` |
| `/unrestrain` | - | Release all currently restrained players | `allium.admin` |
| `/freeze` | - | Freeze players | `allium.freeze` |
| `/unfreeze` | - | Unfreeze players | `allium.unfreeze` |
| `/notes` | - | View player notes | `allium.staff` |
| `/note` | - | Add a note about a player | `allium.staff` |
| `/unnote` | - | Remove a player note | `allium.staff` |
| `/nickname` | `/nick` | Open the nickname customization GUI | `allium.nick.gui` |
| `/editnick` | - | Open the nickname editor GUI | `allium.editnick` |
| `/help` | `/commands` | Displays help | *None (Public / Subcommand-gated)* |

### Custom Items & SpawnerCraft

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/give` | `/i` | Give items to players | `allium.give` |
| `/more` | - | Adds more items to your inventory | `allium.more` |
| `/enchant` | - | Enchant an item in hand | `allium.enchant` |
| `/rename` | - | Rename item in main hand | `allium.rename` |
| `/lore` | - | Mange lore in main hand | `allium.lore` |
| `/skull` | `/head`, `/playerhead` | Get a player's head | `allium.skull` |
| `/spawnercore` | - | Give spawner cores to players (spawner craft) | `allium.spawnercore` |
| `/spawnerhead` | - | Give mob heads to players (mobs from spawner_heads.yml) | `allium.spawnerhead` |
| `/explode` | - | Explodes target player | `allium.explode` |

### Trading Cards & Reliques

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/tradingcards` | `/tc`, `/cards` | Allium Trading Cards — mob cards, levelling and trades | *None (Public / Subcommand-gated)* |
| `/morph` | - | Turn into the mob on your equipped Fabled trading card | *None (Public / Subcommand-gated)* |
| `/frame` | - | Lore frames: which one you get, and building them from frames.yml | *None (Public / Subcommand-gated)* |
| `/reliques` | `/relics` | Open your relic equipment | `allium.reliques` |

### Harvest Agriculture

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/harvest` | `/hf` | Allium Harvest — custom crops and spawner models | *None (Public / Subcommand-gated)* |

### Additional Commands

| Command | Aliases | Description | Default Permission |
|---|---|---|---|
| `/vanish` | `/v` | Toggle vanish mode with level-based visibility system | `allium.vanish` |
| `/v` | `/vanish` | Short alias for vanish command | `allium.vanish` |
| `/party` | - | Manage parties - create, join, leave, info, list | `allium.party` |
| `/locatorbar` | `/partybar`, `/lbar`, `/pbar` | Control locator bar visibility - staff mode, show, hide players | `allium.locatorbar` |

---

## Key Subcommand Details

### `/allium` (Core Administrative Command)
- `/allium reload` — Reloads Allium configuration files, signs, chat, tools, kits, worth, hide, explosions, autorestart, ModGuard, and language files without resetting player runtime state.
- `/allium version` — Displays the running Allium version and loaded official addons.
- `/allium addon <list|download|enable|disable> [addon]` — Lists addons, downloads uninstalled official addons from GitHub Releases (enabling them in `config.yml`; restart required), or toggles installed addons on/off in `config.yml` without deleting their jars (`allium.addon`, default: op).
- `/allium modguard reload` — Reloads `plugins/Allium/modguard.yml` (`modguard.notify` / op).
- `/allium modguard alerts [on|off]` — Toggles in-game ModGuard staff alerts (`modguard.notify`).
- `/allium import essentials [apply <run>]` — Dry-run and fenced import from `plugins/Essentials/` (balances, homes, warps, spawns, logouts, mail, nicknames, ignores, preferences, jails, mutes, account names, `enabledSigns`, and automatic Essentials sign adoption).
- `/allium import legacy [apply <run>]` — Dry-run and fenced import from legacy Allium data.
- `/allium import lang [apply]` — Import customized messages from legacy language files.
- `/allium import tidy` — Archive retired legacy files after migration.
- `/allium adopt-window` — Open a short window to adopt legacy privileged tools on first use (`allium.adoptwindow`, console-only by default).

### `/restore [player]`
Opens the inventory snapshot restoration interface.
- Permissions:
  - `allium.restore` — Restore own inventory.
  - `allium.restore.others` — Open and restore snapshots for other players.
  - `allium.restore.edit` — Move items between snapshot and administrator inventory; save Manual snapshots.

### `/tradingcards` (Trading Cards Management)
Alias: `/cards`
- `/cards give <player> <mob> [tier]` — Awards a mob card.
- `/cards inspect` — Inspects the currently held card.
- `/cards boosts [player]` — Views the active bonuses of equipped cards.
- `/cards reload` — Reloads card definitions, boost tables, and head trade values.

### `/harvest` (Harvest Agriculture)
Alias: `/hf`
- `/harvest crop plant <crop> [normal|golden|gigantic]` — Plants a crop at target location.
- `/harvest crop inspect` — Inspects growth stage, moisture, and soil properties.
- `/harvest crop grow [stages]` — Forces growth stages on target crop.
- `/harvest spawner inspect` — Inspects spawner model overlay properties.
- `/harvest spawner refresh` — Refreshes spawner visual displays.
- `/harvest reload` — Reloads crops, fertilizers, sprinklers, and spawner model configurations.

### `/reliques` (Custom Relics & Equipment)
Alias: `/relics`
- `/reliques` — Opens the 7-slot equipment GUI.
- `/reliques give <player> <item-id>` — Gives a custom relic item.
- `/reliques reload` — Reloads slot definitions, items, and rebuilds the resource pack.

---

## Permission Reference

Allium provides over 460 granular permission nodes to enable precise control over user and staff capabilities.

### Administrative & Wildcard Permissions
| Permission | Default | Description |
|---|---|---|
| `allium.*` | `op` | Full access to all Allium commands and features. |
| `allium.warps.*` | `op` | Access to teleport to all public and private warps. |
| `allium.warp.overwrite.*` | `op` | Permission to overwrite any existing warp. |
| `allium.sethome.<number>` | `op` | Sets the maximum home count for the permission group (e.g., `allium.sethome.5`). |
| `allium.sethome.unlimited` | `op` | Allows setting an unlimited number of homes. |
| `allium.restore.edit` | `op` | Allows modifying snapshot contents inside `/restore` GUI. |
| `allium.sign.placeholderapi` | `op` | Allows placing and editing dynamic live signs. |
| `modguard.bypass` | `op` | Bypasses client mod detection kicks. |
| `modguard.notify` | `op` | Receives alerts when unauthorized client mods are detected. |

### Chat & MiniMessage Permissions
| Permission | Default | Description |
|---|---|---|
| `chat.minimessage.color.*` | `op` | Allows usage of all named MiniMessage colors. |
| `chat.minimessage.format.*` | `op` | Allows usage of all MiniMessage formatting tags (`<bold>`, `<italic>`, `<underlined>`, etc.). |
| `chat.minimessage.gradient` | `op` | Allows usage of `<gradient>` tags in chat. |
| `chat.minimessage.rainbow` | `op` | Allows usage of `<rainbow>` tags in chat. |
| `chat.minimessage.hover` | `op` | Allows embedding hover events in chat messages. |
| `chat.minimessage.click` | `op` | Allows embedding click events in chat messages. |
| `chat.placeholderapi` | `op` | Allows resolving PlaceholderAPI placeholders within chat messages. |
| `chat.channel.spy` | `op` | Allows spying on all private and localized channels. |

### Individual Color Permissions
Individual color access can be granted using `chat.minimessage.color.<color>`:
`black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`.

### Individual Format Permissions
Formatting tags can be granted using `chat.minimessage.format.<tag>`:
`bold`, `italic`, `underline`, `strikethrough`, `obfuscated`, `reset`.
