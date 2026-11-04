# Inventory Restore Snapshots

Allium features an enterprise-grade player inventory backup and restoration system accessible via `/restore [player]`.

It protects player inventories, equipped armor, offhand items, experience, and ender chest contents across unexpected server crashes, deaths, and administrative rollbacks.

---

## Snapshot Lifecycle & Triggers

Snapshots are captured automatically upon key gameplay events:

| Snapshot Type | Trigger Event | Persistence |
|---|---|---|
| `DEATH` | Fired when a player dies. Captures the full inventory state before drops. | Database |
| `LOGIN` | Fired when a player joins the server. | Database |
| `TELEPORT` | Captured prior to major cross-world or long-distance teleports. | Database |
| `AUTOSAVE` | Periodic automated server checkpoint. | Database |
| `MANUAL` | Authored manually by an administrator inside the restore GUI. | Database |

### Restart & Crash Survival
Unlike traditional memory-cached plugins:
- Snapshots are immediately committed to persistent database storage (H2 / HikariCP).
- On server startup, Allium does not treat partial startup logins as authoritative caches. It loads historical database records before presenting the GUI, guaranteeing that pre-restart snapshots are never hidden or lost.
- On shutdown, pending asynchronous snapshot writes are synchronously flushed to disk before the database pool disconnects.

---

## Configurable Retention & Pruning

Snapshot retention is controlled in `plugins/Allium/config.yml`:

```yaml
restore:
  snapshot-retention-days: 30 # Number of days to retain snapshots
```

- A daily automated maintenance task deletes snapshots older than `snapshot-retention-days`.
- Server startup initiates a prune pass to clear expired records.
- Setting `snapshot-retention-days` to `0` or a negative value preserves all snapshot history indefinitely.
- Administrators can trigger an instant purge at any time using:
  ```
  /core purge restoresnapshots
  ```

---

## Interactive GUI Session Editor

Administrators with `allium.restore.edit` (default: OP) can visually inspect, modify, and restore player data through an interactive inventory panel:

```
┌─────────────────────────────────────────────────────────────┐
│                   Restore Session Viewer                    │
├─────────────────────────────────────────────────────────────┤
│  [Storage Row 1] [Storage Row 1] ... [Storage Row 1]        │
│  [Storage Row 2] [Storage Row 2] ... [Storage Row 2]        │
│  [Storage Row 3] [Storage Row 3] ... [Storage Row 3]        │
│  [Hotbar Slots 1 - 9]                                       │
│  [Boots] [Leggings] [Chestplate] [Helmet] [Offhand]         │
├─────────────────────────────────────────────────────────────┤
│ [Back] [Save as Manual Snapshot] ... [Restore to Target]    │
└─────────────────────────────────────────────────────────────┘
```

### Key Capabilities:
- **Direct Item Editing**: Shift-click, drag, or swap items directly between the snapshot interface and the administrator's inventory.
- **Ender Chest Navigation**: Dedicated sub-viewer inspecting the player's ender chest. Edits made in either the main inventory or ender chest viewer are preserved across submenus.
- **Save as Manual Snapshot**: Raw slot 46 (and slot 28 in ender chest) allows saving the currently modified GUI state as a brand new `MANUAL` snapshot entry. This creates an unalterable audit record before restoration.
- **Target Restoration**: Restores the items directly into an online player's active inventory, or queues the restore to apply automatically on their next login if offline.
