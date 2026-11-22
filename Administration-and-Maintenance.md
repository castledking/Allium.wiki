# Administration, Importers & Maintenance

Allium provides safe live reloads, dry-run/fenced data importers for Essentials and legacy Allium, scheduled restarts, command hiding, regenerating explosions, and alt detection.

---

## 1. Core Administration (`/allium`)

- `/allium reload` — Safely reloads `config.yml`, language files, signs, chat, tools, kits, worth, hide, explosions, autorestart, and ModGuard without dropping player session state (timed flight, vanish, preferences, economy).
- `/allium version` — Displays the running Allium version and loaded addons.
- `/allium modguard <reload|alerts [on|off]>` — Reloads `modguard.yml` or toggles staff alerts.
- `/allium adopt-window` — Opens a short window to adopt legacy privileged tools on first use (console-only by default).

---

## 2. Importing Data (`/allium import`)

Allium includes transactional, ledger-tracked importers that always require a read-only dry run before applying:

### Importing from Essentials / EssentialsX
1. Keep your `plugins/Essentials/` directory on the server (or point `source:` in `plugins/Allium/import/essentials.yml` to it; add optional `worlds:` mappings if world names changed).
2. Run `/allium import essentials` for a read-only dry run. Review `plugins/Allium/import/essentials/<run>/summary.txt`.
3. With no players online (logins are automatically fenced during apply), run:
   ```
   /allium import essentials apply <run>
   ```
4. **What gets imported**:
   - Economy balances (journaled via Allium's economy engine, including Floodgate `.`-prefixed Bedrock accounts)
   - Player homes, warps, and default/group spawns (`spawn.yml`)
   - Logout locations, nicknames, ignore lists, player preferences (`paytoggle`, `tptoggle`, `msgtoggle`, `socialspy`, `payconfirm`, `tpauto`)
   - Legacy and structured mail
   - Jails (`jail.yml` / `jails.yml`), active mutes, jailed assignments, and player account names
   - Supported `enabledSigns` from `Essentials/config.yml` (merged into `plugins/Allium/config.yml`)
   - Automatic Essentials dark-blue (`§1[Type]`) sign adoption in loaded chunks immediately, plus automatic adoption on chunk load or click for unloaded chunks.

### Importing from Legacy Allium & Language Files
- `/allium import legacy [apply <run>]` — Imports legacy Allium homes, warps, logout locations, and data.
- `/allium import lang [apply]` — Merges customized messages from legacy language files.
- `/allium import tidy` — Archives retired legacy files after migration.

---

## 3. Scheduled Restarts (`plugins/Allium/autorestart.yml`)

Configured in `plugins/Allium/autorestart.yml` (managed with `/autorestart` and `/voterestart`):
- Fixed wall-clock restart times in a configured timezone (`UTC`, etc.)
- Pre-commands (`save-all`) run before shutdown
- Configurable countdown broadcasts and Discord warning announcements

---

## 4. Command Hiding (`plugins/Allium/hide.yml`)

Independently controls command execution and tab-completion visibility per permission group, with unsafe-command blocking (`plugins`, `pl`, `version`, etc.) and namespaced command filtering.

---

## 5. Regenerating Explosions (`plugins/Allium/explosions.yml`)

Regenerates blocks broken by creepers, ghast fireballs, `/antioch`, `/fireball`, `/explode`, and related commands after a configurable delay — restoring container contents, torches, signs, doors, and falling blocks cleanly in bottom-up order, even across server restarts or crashes.

---

## 6. Alt Detection & World Pregeneration

- **Alt Detection**: Tracks IP history and assigns configured alt groups via LuckPerms; manage exemptions with `/altexempt <add|remove|list> [player]`.
- **World Pregeneration (`/pregen`)**: Provided by the official **Ores** addon (`Addon-Ores-1.0.0.jar`, configured in `plugins/Ores/config.yml`).
