# Reliques Equipment System

The Allium Reliques module provides a native, seamless custom equipment system (`/reliques` or `/relics`) that removes legacy external dependencies on AbyssalLib or standalone Relique plugins.

All files live in `plugins/Allium/reliques/`:
- `config.yml` — Enable flag, GUI options, loot defaults, and resource-pack delivery.
- `slots.yml` — Slot order, capacities, icons, and death loss rules.
- `items.yml` — Relic items, custom models, attributes, and abilities.
- `pack/` — Source resource pack textures and models.
- `resourcepack.zip` — Generated resource pack deployed via ResourcePackManager (RSPM).

---

## 1. The 7-Slot Equipment Interface

Running `/reliques` (or `/relics`) opens a custom 1-row textured GUI with pagination controls:

```
┌─────────────────────────────────────────────────────────────┐
│                    Reliques Equipment                       │
├─────────────────────────────────────────────────────────────┤
│  [Charm]  [Head]  [Chest]  [Belt]  [Ring 1]  [Ring 2] [Card]│
└─────────────────────────────────────────────────────────────┘
```

### Supported Slots:
- **Charm** (Slot 1): Charms and amulets.
- **Head** (Slot 2): Accessory headwear, crowns, and glasses.
- **Chest** (Slot 3): Capes, cloaks, and badges.
- **Belt** (Slot 4): Utility belts, pouches, and quivers.
- **Ring** (Slots 5 & 6): Dual ring slots for magical rings and bands.
- **Card** (Slot 7): Houses the active Allium Trading Card, channeling leveling XP and passive mob bonuses.

---

## 2. Interaction Mechanics

- **Equipping**: Left-click or shift-click an eligible relic in your inventory to equip it into the corresponding slot. Right-clicking a held relic in your hand immediately equips it into the first available slot.
- **Unequipping**: Left-click an equipped item to lift it onto your cursor, or shift-click to return it to inventory.
- **Card Shortcut**: Right-clicking (or pressing `Q` drop key) on the equipped Card slot directly opens the Trading Card Workshop menu.
- **Protection**: Curse of Binding prevents removal. GriefPrevention claim tool safety prevents stick-based relics from accidentally inspecting claim boundaries.

---

## 3. Death & Loss Rules

Configured per slot in `slots.yml`:
- `KEEP`: Relics in this slot persist through player deaths.
- `DROP`: Relics drop at the death location.
- `DESTROY`: Relics are permanently lost upon death.

By default, the `card` slot is set to `KEEP`, protecting leveled trading cards from being lost in lava or the void.
