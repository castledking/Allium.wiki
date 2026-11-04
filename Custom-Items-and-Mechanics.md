# Custom Items and Gameplay Mechanics

Allium provides an extensive suite of custom gameplay tools, items, and mechanics designed to enrich the survival and economy experience.

---

## 1. Custom Item Storage (`/core item`)

Allium features a hybrid-fidelity custom item snapshot engine located in `plugins/Allium/items/<name>.yml`:

- **Lossless Snapshotting**: Captures complete vanilla `ItemStack` NBT and Spigot Persistent Data Containers (PDC).
- **ItemTag & ItemEdit Support**: Automatically stores and restores ItemTag custom flags (`usable`, `placeable`, `tradeable`, `enchantable`, `smithing_table`, etc.) and effects without needing external command hooks.
- **Human-Readable YAML**: Key item properties (display name, lore, material, custom model data, attributes, and enchantments) are formatted for easy manual editing in text editors.

### Commands:
- `/core item add <name>` — Captures the held item into `plugins/Allium/items/<name>.yml`.
- `/core item give <player> <name> [amount]` — Reconstructs and gives the exact item.
- `/i ci:<name>` — Alias integration for give commands.

---

## 2. Tree Axe

The **Tree Axe** allows players to chop down entire connected trees by breaking a single log block:
- **Vein Felling**: Detects matching connected logs and leaves upward from the broken block.
- **Durability Scaling**: Deducts item durability equivalent to the number of blocks felled.
- **Safety**: Honors protection plugins (WorldGuard, GriefPrevention, Towny).
- **Permission**: `allium.treeaxe.use` (default: true).

---

## 3. Spawner Type Changer & SpawnerCraft

Allium introduces deep spawner customization and crafting mechanics:
- **Spawner Type Changer**: Right-clicking a mob spawner with a configured changer item alters the spawner's spawned entity.
  - Permission `allium.spawnerchanger.use` — General access to common mob changers.
  - Permission `allium.spawnerchanger.any` — Bypass restrictions to change spawners to boss or restricted mob types.
- **Spawner Heads & Plushies**: Collectible mob heads can be converted into decorative plushies or utilized in crafting recipes for custom spawners.

---

## 4. Financial & Reward Items

Allium includes native physical items for trading economy and experience:
- **Bank Cheques (`/cheque <amount>`)**: Converts player economy balance into a physical, tradeable bank note item. Right-clicking redeems the funds.
- **Experience Bottles (`/xpbottle <amount>`)**: Bottles a player's experience points into a physical bottle for trading or banking.
- **Reward Vouchers (`/voucher`)**: Pre-configured redeemable tickets (defined in `vouchers.yml`) that execute commands, award permissions, or grant custom ranks upon redemption.

---

## 5. Restraints & Handcuffs

For roleplay and staff moderation, Allium includes a complete restraint mechanic:
- `/handcuffs [player]` — Restrains the target player, preventing movement, teleportation, item drops, and command usage.
- `/unrestrain [player]` — Releases the handcuffed player.
- **Combat Logging Prevention**: If a player logs out while restrained, Allium triggers configured console commands (such as broadcasting an alert or applying a punishment).

---

## 6. Flight & Slow Fall Controls

- `/fly [player] [time]` — Toggles permanent or timed flight (TempFly).
  - Remaining flight seconds are stored in persistent database storage and survive server restarts and plugin reloads.
- `/toggleslowfall` — Toggles the automatic slow-fall parachute effect upon flight expiration or falling from high altitudes.
- **Creeper Explosion Rollback**: Damage caused by creeper explosions automatically regenerates block by block at the configured `creeper-explosion-regen-speed`.
