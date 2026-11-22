# Interactive Signs

Allium provides 22 interactive sign types with full EssentialsX syntax compatibility, short price display (`$1K`, `$1.5M`), paid-sign economy reservations, per-player click rate limiting, and seamless Essentials dark-blue (`§1`) sign adoption.

---

## Enabling Signs

Uncomment the sign types you want to allow in `plugins/Allium/config.yml` under `enabledSigns:` and run `/allium reload`:

| Sign Header | Aliases | Line 2 | Line 3 | Line 4 | Description |
| --- | --- | --- | --- | --- | --- |
| `[Balance]` | — | *(blank)* | *(blank)* | *(blank)* | Shows the clicking player's balance. |
| `[Warp]` | — | `<warp>` | `[group]` | `[price]` | Teleports player to a warp. |
| `[Kit]` | — | `<kit>` | `[group]` | `[price]` | Claims a kit (supports price override on line 4). |
| `[Mail]` | — | *(blank)* | *(blank)* | *(blank)* | Opens/reads the player's mailbox. |
| `[Heal]` | — | *(blank)* | *(blank)* | `[price]` | Heals the clicking player. |
| `[Repair]` | — | `hand` / `all` | *(blank)* | `[price]` | Repairs held item or full inventory. |
| `[Disposal]` | — | *(blank)* | *(blank)* | *(blank)* | Opens a trash disposal inventory. |
| `[Info]` | — | `<chapter>` | *(blank)* | *(blank)* | Displays a chapter from `info.txt`. |
| `[Color]` | `[Colour]` | *(any)* | *(any)* | *(any)* | Allows `&` color codes on the sign. |
| `[Workbench]` | — | *(blank)* | *(blank)* | *(blank)* | Opens a crafting table. |
| `[Anvil]` | — | *(blank)* | *(blank)* | *(blank)* | Opens an anvil. |
| `[Cartography]` | — | *(blank)* | *(blank)* | *(blank)* | Opens a cartography table. |
| `[Grindstone]` | — | *(blank)* | *(blank)* | *(blank)* | Opens a grindstone. |
| `[Loom]` | — | *(blank)* | *(blank)* | *(blank)* | Opens a loom. |
| `[Smithing]` | — | *(blank)* | *(blank)* | *(blank)* | Opens a smithing table. |
| `[Gamemode]` | — | `survival` / `creative` / `adventure` / `spectator` | *(blank)* | `[price]` | Switches the player's gamemode. |
| `[Time]` | — | `day` / `night` / `<ticks>` | *(blank)* | `[price]` | Sets world time. |
| `[Weather]` | — | `sun` / `storm` / `thunder` | *(blank)* | `[price]` | Sets world weather. |
| `[RandomTeleport]` | `[RTP]` | `[location]` | *(blank)* | `[price]` | Random teleports using `rtp.yml`. |
| `[Free]` | — | `<item>` | *(blank)* | `[price]` | Opens a 36-slot dispenser inventory filled with the item. |
| `[Enchant]` | — | `<item>` or `*` | `<enchant>[:level]` | `[price]` | Enchants the held item (`allium.signs.enchant.allowunsafe` + `allow-unsafe-enchants: true` for unsafe levels). |
| `[Spawnmob]` | — | `<amount>` | `<mob[:data]>` | `[price]` | Spawns mobs at the player. Supports mob data such as `wolf:tamed` (tames the wolf directly to the clicking player). |

---

## Short Price Formatting

With `sign-short-prices: true` (default), prices on line 4 of `$1,000` or more are formatted compactly so they always fit on signs:

- `$100` -> `$100`
- `$1000` -> `$1K`
- `$1100` -> `$1.1K`
- `$1250` -> `$1.25K`
- `$1500000` -> `$1.5M`

Set `sign-short-prices: false` in `config.yml` to use standard comma formatting (`$1,000`).

---

## Permissions

Each sign type `<type>` uses three permissions:
- `allium.signs.create.<type>` (default: op)
- `allium.signs.use.<type>` (default: true for player utility signs; op for admin signs like `gamemode`/`time`/`weather`)
- `allium.signs.break.<type>` (default: op)

Using a `[Spawnmob]` sign only requires `allium.signs.use.spawnmob` — survival players do **not** need `/spawnmob` or `allium.spawnmob.<mob>`.

---

## Seamless Essentials Sign Migration

Existing Essentials/EssentialsX dark-blue (`§1[Type]`) signs in your worlds convert automatically into Allium's signed PDC identity when:
- You apply `/allium import essentials apply <run>` (adopts all loaded chunks immediately and writes `plugins/Allium/import/essentials-signs-adopted` so unloaded chunks migrate automatically on chunk load or first player click), **or**
- You enable `adopt-essentials-signs: true` in `plugins/Allium/config.yml`.
