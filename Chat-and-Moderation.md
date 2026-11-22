# Chat, Moderation & ModGuard

Allium unifies chat formatting, private messaging, staff discipline, Discord feeds, and client-modification detection (`ModGuard`) in one modular suite.

---

## Chat Formatting & Hover Tooltips

- **Formats**: Supports legacy `&` colors, `&#RRGGBB` hex colors, and MiniMessage tags.
- **Per-Group Formats**: Configure `chat-format.default` and optional `chat-format.groups` in `plugins/Allium/config.yml` (matched against the player's primary LuckPerms/Vault group).
- **Hover Tooltips & Frames**: Configure per-group hover lines and click actions under `chat-hover.groups`. When the **Curios** addon is installed, `[frame:...]` tokens render custom textured hover frames.
- **Join & Quit Messages**: Customizable under `join-and-quit-messages:` in `config.yml`.
- **Mentions & Nicknames**: `@player` ping mentions and persistent `/nick` with impersonation protection (`allium.nick.impersonate`).

---

## Real-Time Message Deletion (`/deletemsg`)

With PacketEvents installed, Allium tracks rendered chat lines by invisible identity markers. Running `/deletemsg <id>` (or clicking the staff hover trash trigger configured via `chat-hover.delete-hover-mode`) clears the client's chat buffer (`chat.deletion_resend.clear_lines`) and replays the remaining clean history without the deleted message.

---

## Private Messaging & Social Preferences

- `/msg <player> <message>` (`/tell`, `/w`, `/whisper`) and `/reply <message>` (`/r`)
- `/ignore <player>` / `/unignore <player>`
- `/msgtoggle` — Toggle accepting incoming private messages
- `/messagesounds` (`/mfx`) — Adjust or mute notification sound volume
- `/socialspy` — Staff view of delivered private messages

All preferences persist to SQLite/MySQL and reload cleanly across restarts.

---

## Staff Moderation & Discipline

All discipline records are persisted with audit trails and optional Discord reporting (`discord.channels.moderation`, `notes`, `reports`, `escalations`):

- **Punishments**: `/ban`, `/tempban`, `/ipban`, `/unban`, `/mute`, `/unmute`, `/mutes`, `/jail`, `/unjail`, `/setjail`, `/deljail`, `/freeze`, `/unfreeze`, `/kick`, `/warn`, `/warnings`, `/notes`
- **Staff Inspection**: `/vanish`, `/invsee`, `/enderchest`, `/commandspy`, `/spectate`, `/whois`, `/seen`, `/near`, `/list`
- **Reports & Escalations**: `/report <player> <reason>` notifies online staff (`allium.report.receive`) and posts to the Discord reports feed; `/escalate` forwards cases to senior staff/Discord.
- **Staff Hierarchy**: Configured via `moderation.discipline.staff-rank-permissions` in `config.yml`.

---

## ModGuard (`plugins/Allium/modguard.yml`)

ModGuard detects modified clients using client brand strings, registered plugin channels, Forge/Lunar mod lists, and (when PacketEvents is installed) a sign translation probe that checks mod-specific translation keys.

- **Configuration**: `plugins/Allium/modguard.yml` (on first boot, automatically migrates legacy `modguard/config.yml`, `modguard/rules.yml`, or legacy `config.yml` `modguard:` settings and writes a report to `plugins/Allium/import/modguard-migration.txt`).
- **Commands**:
  - `/allium modguard reload` — Reloads `modguard.yml` live.
  - `/allium modguard alerts [on|off]` — Toggles in-game ModGuard staff alerts for your session.
- **Permissions**:
  - `modguard.notify` (default: op) — Receive in-game ModGuard alerts.
  - `modguard.bypass` (default: false) — Exempt a player from ModGuard checks (operators are always exempt).
