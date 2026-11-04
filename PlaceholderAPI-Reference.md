# PlaceholderAPI Reference

Allium provides native integration with **PlaceholderAPI** (PAPI) through the `%allium_*%` expansion identifier.

All placeholders are thread-safe and optimized for Folia regional threading.

---

## Quick Reference Table

| Category | Placeholder Identifier | Description | Return Example |
|---|---|---|---|
| **System** | `%allium_ping%` | Diagnostic ping testing if the Allium expansion is registered | `ok` |
| **Flight** | `%allium_fly%` | Current flight state (`yes`, `temporary`, `temporary-paused`, `no`) | `temporary` |
| **Flight** | `%allium_fly_time%` | Remaining timed flight duration (full string) | `1d 12h 30m` |
| **Flight** | `%allium_fly_time_short%` | Remaining timed flight duration (max 2 units) | `1d 12h` |
| **God Mode** | `%allium_god%` | Whether god mode is active (`yes` or `no`) | `yes` |
| **Nicknames** | `%allium_nickname%` | Formatted nickname (defaults to username if none set) | `&cCastle` |
| **Nicknames** | `%allium_nickname_raw%` | Raw unformatted nickname | `Castle` |
| **Display** | `%allium_displayname%` | Player's active display name | `[VIP] Player` |
| **Gradients** | `%allium_gradientdisplayname%` | Animated gradient display name | MiniMessage string |
| **Gradients** | `%allium_phase-mm-g%` | Formatted forward phase gradient tag | `<gradient:#ff0000:#0000ff:0.5>` |
| **Gradients** | `%allium_-phase-mm-g%` | Formatted reverse phase gradient tag | `<gradient:#0000ff:#ff0000:0.5>` |
| **Mail** | `%allium_reply%` | Target player available for `/reply` | `Notch` |
| **Mail** | `%allium_mail_unread%` | Count of unread mail messages | `3` |
| **Mail** | `%allium_mail_gifts%` | Count of unclaimed package gifts | `1` |
| **Scoreboard** | `%allium_team_name%` | Name of the player's scoreboard team | `Admins` |
| **Scoreboard** | `%allium_team_color%` | Team color name | `RED` |
| **Scoreboard** | `%allium_team_prefix%` | Team prefix text | `[Admin] ` |
| **Scoreboard** | `%allium_team_suffix%` | Team suffix text | ` [Staff]` |
| **Scoreboard** | `%allium_team_displayname%` | Team formatted display name | `Administrators` |
| **Glow** | `%allium_glow_spectator_only%` | Glow effect status for spectator visibility | `true` |
| **Staff** | `%allium_spy%` | Name of player currently being spied on | `Steve` |
| **Staff** | `%allium_spy_target%` | Target player of `/spy` session | `Steve` |
| **World Time**| `%allium_world_date%` | In-game world calendar date | `Year 1, Spring 14` |
| **World Time**| `%allium_world_time%` | In-game time in 12-hour AM/PM format | `02:30 PM` |
| **World Time**| `%allium_world_time_24h%` | In-game time in 24-hour format | `14:30` |
| **Restart** | `%allium_restart_time%` | Human-readable time remaining until auto-restart | `1h 45m` |
| **Restart** | `%allium_restart_seconds%` | Seconds remaining until auto-restart | `6300` |
| **Restart** | `%allium_restart_scheduled%` | Whether a restart countdown is currently active | `true` |

---

## Detailed Category Guides

### 1. Homes Placeholders

Allium exposes both indexed (`1`, `2`, `3`) and named home lookups:

```
%allium_homes_max%             # Maximum home limit (considers permission and /core sethomes override)
%allium_homes_set%             # Number of homes the player has set
%allium_home_<#|name>_location% # Full location (World: X, Y, Z, Yaw, Pitch)
%allium_home_<#|name>_world%    # World name of the home
%allium_home_<#|name>_x%        # X coordinate (2 decimal places)
%allium_home_<#|name>_y%        # Y coordinate (2 decimal places)
%allium_home_<#|name>_z%        # Z coordinate (2 decimal places)
%allium_home_<#|name>_yaw%      # Yaw angle (1 decimal place)
%allium_home_<#|name>_pitch%    # Pitch angle (1 decimal place)
```

**Examples:**
- `%allium_home_1_x%` → `124.50`
- `%allium_home_base_location%` → `world: 100.5, 64.0, -250.2`

---

### 2. Balance & Baltop Placeholders

Allium provides high-speed, cached Baltop rankings:

| Baltop Placeholder | Description | Example Output |
|---|---|---|
| `%allium_baltop_rank%` | Current player's rank number | `1` |
| `%allium_baltop_rank_formatted%` | Current player's rank with suffix | `1st` |
| `%allium_baltop_player_<rank>%` | Display name of player at `<rank>` | `Notch` |
| `%allium_baltop_player_stripped_<rank>%` | Raw username of player at `<rank>` | `Notch` |
| `%allium_baltop_balance_<rank>%` | Raw floating-point balance | `150240.50` |
| `%allium_baltop_balance_commas_<rank>%` | Formatted with commas | `150,240.50` |
| `%allium_baltop_balance_fixed_<rank>%` | Integer balance without decimals | `150240` |
| `%allium_baltop_balance_formatted_<rank>%` | Compact currency notation | `150.24K` |

---

### 3. Teleportation & Location Placeholders

Track teleport requests, cooldowns, and critical locations:

- `%allium_teleport_cooldown%` — Seconds remaining until the player can issue another `/tp` or `/tpa` request.
- `%allium_teleport_expires%` — Seconds until the incoming/outgoing teleport request expires.
- `%allium_teleport_requests%` — Number of pending incoming teleport requests.
- `%allium_teleport_toggled%` — `true` if player has `/tptoggle` enabled (allowing requests), or `false`.
- `%allium_back_location%` — Coordinate string of the player's `/back` destination (previous teleport or death).
- `%allium_spawn_location%` — World spawn coordinate string.
- `%allium_logout_location%` — Location where the player last disconnected.
- `%allium_spectator_location%` — Position before entering spectator mode.

---

### 4. Command Security & Permissions

Dynamically verify whether the viewing player is authorized to view or execute a command (used for custom menus, dialogs, and action bars):

```
%allium_command_<command>_canuse%   # Returns "yes" or "no"
%allium_command_<command>_cansee%   # Returns "yes" or "no"
```

**Example:**
`%allium_command_warp_canuse%` → `yes`

---

### 5. Moderation Violations

Allium's anti-cheat and moderation integration tracks player violation counts:

```
%allium_movement_cheats%
%allium_unfair_advantage%
%allium_item_duping%
%allium_creating_lag_machines%
%allium_killing_players_pets%
%allium_disobeying_staff%
%allium_inappropriate_builds%
%allium_inappropriate_skins%
%allium_inappropriate_username%
%allium_offensive_remark%
%allium_staff_disrespect%
%allium_controversial_topics%
%allium_adult_content%
%allium_death_wishing%
%allium_ban_evasion%
```

Each placeholder returns the logged integer count of confirmed infractions.

---

### 6. Live Sign Placeholders

> [!NOTE]
> Allium features packet-level dynamic sign rendering. When written by a player with `allium.sign.placeholderapi`, **any** valid PlaceholderAPI placeholder written onto a sign (such as `%player_name%` or `%server_online%`) is rendered uniquely for each viewer in real time.
> See the [Live Sign Placeholders](Live-Signs) documentation for full implementation details.
