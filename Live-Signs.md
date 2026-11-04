# Live Sign Placeholders

Allium includes a packet-level dynamic sign rendering engine. World signs containing **PlaceholderAPI** placeholders render personalized values for each player viewing the sign, updating in real time without modifying the actual block state in the world.

---

## Why Live Signs?

In vanilla Minecraft and standard plugins:
- Signs with placeholders are resolved once when written, baking the writer's name or the server count at that instant permanently into the block entity.
- Updating signs on the fly previously required rewriting the block in the world and resending chunks, causing network overhead, lighting recalculations, and block flickering.

**Allium's Solution:**
- The sign in the world remains untouched with its original placeholder text (e.g. `%player_name%` or `%server_online%`).
- Outbound block entity packets destined for individual players are intercepted by **PacketEvents**.
- Each player's local region thread resolves their placeholders and writes the parsed, formatted text into the network packet on the fly.
- When chunks are loaded, or when values change, Allium pushes targeted block entity update packets directly to nearby viewers.

---

## Configuration

In `plugins/Allium/config.yml`:

```yaml
signs:
  placeholders:
    live: true          # Set to false to bake placeholders once upon writing
    refresh-ticks: 20   # Interval (in ticks) for checking nearby live sign value updates
    range: 64           # Distance in blocks within which signs dynamically refresh
```

Changes can be reloaded on the fly using `/core reload`.

---

## Security & Permission Model

Allowing arbitrary placeholders on signs can be dangerous if unprivileged players could place IP or sensitive balance placeholders. Allium solves this with an approvals model:

1. **Permission Required**: `allium.sign.placeholderapi` (default: operators).
2. **Sign Approval Tagging**: When a player with this permission writes a sign, each placeholder is validated and recorded into the block's persistent data container (`allium:live_sign_front` and `allium:live_sign_back`).
3. **Editing Safeguard**: Non-permissioned players can still edit existing signs (e.g., fixing a typo on another line), but any new placeholder they write is rejected and remains plain text.
4. **Item Block Data Protection**: Creative pick-block (Ctrl+Middle Click) preserves tile entity data on sign items. If an unprivileged player attempts to place an item carrying live placeholder tags, Allium detects the lack of permission and immediately wipes the live data upon block placement.

---

## Technical Details & Behavior

- **Editor Pass-through**: When an authorized player right-clicks to edit a live sign, Allium sends the sign's unparsed raw text to the player's client. This ensures the sign editor displays `%player_name%` instead of the baked username, preventing accidental overwriting.
- **Formatting Support**: Values support MiniMessage, hex codes, and legacy color codes. Uncolored values automatically adopt the dye color of the sign.
- **Length Capping**: To prevent visual overflow and packet exploits, individual placeholder replacements are capped at 384 characters.
