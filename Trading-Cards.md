# Curios — Trading Cards & Relics

> [!NOTE]
> Provided by the official **Curios** addon (`Addon-Curios-1.0.0.jar` in `plugins/Allium/addons/`). Configuration lives in `plugins/Curios/config.yml`, and its bundled textured resource pack merges automatically into Allium's pack delivery.

The Curios addon combines collectible mob trading cards, 7-slot relic equipment (`/curios` / `/relics`), mob morphing, `/frame` displays, and chat hover frames. Cards drop from mobs across 5 tiers, gain XP and level up as you play, roll escalating economy bonus slots, and trade in for mob heads (using SpawnerCraft heads when installed).
- `cards/<mob>.yml` — Optional per-mob overrides.

---

## 1. Rarity Bands & Quality Rolls

Every card dropped or generated belongs to one of five distinct quality tiers:

| Tier | Frame Visual | Signature Traits | Unlocked Bonus Slots |
|---|---|---|---|
| **Simple** | Bronze Frame | Luck, Strength, Speed | 1 |
| **Elite** | Silver Frame | Luck, Strength, Speed | 2 |
| **Ultimate** | Gold Frame | Luck, Strength, Speed, Health | 3 |
| **Legendary** | Diamond Frame | Luck, Strength, Speed, Health | 4 |
| **Fabled** | Prismatic Frame | Luck, Strength, Speed, Health, Wisdom | 5 |

### The Quality Roll
When a mob is killed by a player, Allium performs a **single weighted roll** across the configured tier distribution. One draw, one outcome. The card drop chance is evaluated first against player looting modifiers and card drop bonuses.

---

## 2. Card Leveling & XP Sources

XP is awarded to the card equipped in the player's native relic `card` slot (accessed via `/reliques`). Partial XP is written directly to the item's persistent data.

### XP Sources
| Activity | Default XP Awarded | Notes |
|---|---|---|
| Mob Kills | 4 XP | Must be player-attributed. |
| Vanilla & LiteFish Catch | 4 XP | Base fishing catch. |
| Large LiteFish Catch | +12 XP | Awarded on trophy catches. |
| EcoJobs Work | Job XP × 1.5 | Dynamically scales with accepted job work. |
| Quest Completion | 25 × Difficulty | Integrated with server quest engine. |
| Allium Crop Harvest | 2 XP | Awarded when harvesting mature crops. |
| Advancements | 20 XP | One-time award per unique advancement. |
| Animal Breeding | 40 XP | Cooldown: once per mob type per 7 days. |
| AuraSkills Abilities | 3 XP | 30-second internal cooldown. |

### Level-up Announcements & Coalescing
To eliminate chat spam when receiving large XP batches, Allium coalesces nearby level gains into a single broadcast window (10 ticks / ~0.5s). Multiple level gains produce a single clean notification (e.g. `Level 2 → 4`) accompanied by an audio cue.

---

## 3. Boosts & Abilities

Cards feature two categories of stat amplifiers:
1. **Signature Boosts**: Baked into the card based on its tier (e.g., Strength, Health, Speed). Signature boost values automatically scale upwards as the card levels up.
2. **Bonus Sockets**: Modifiers socketed into available card slots (1 to 5 depending on tier). Players can roll and reroll bonus sockets in the Card Workshop menu.

---

## 4. Card Workshop & Menus

Right-clicking a card in inventory, or interacting with an equipped card in `/reliques`, opens the five-row interactive card workshop (powered by custom Nexo textures):

```
┌─────────────────────────────────────────────────────────────┐
│                      Card Home Menu                         │
├─────────────────────────────────────────────────────────────┤
│                       [Card Display]                        │
│                                                             │
│   [Bonuses / Sockets]    [Merge Cards]    [Trade for Head]  │
│        (Slots 36-38)     (Slots 39-40)      (Slots 41-42)   │
└─────────────────────────────────────────────────────────────┘
```

- **Bonuses Menu (`gui_card_boosts`)**: View active stats, unlock sockets, and apply socket modifications.
- **Merge Menu (`gui_merge`)**: Combine duplicate cards of the same tier to progress towards tier upgrades or reroll traits.
- **Trade Menu (`gui_trade`)**: Exchange maxed or unwanted cards for collectible mob heads.

---

## 5. Commands & Utilities

- `/cards inspect` — Detailed readout of the held card's stats, XP, and boosts.
- `/cards boosts [player]` — Inspect active boosts granted by equipped cards.
- `/cards give <player> <mob> [tier]` — Admin grant for custom cards.
- `/morph [mob]` — Disguise as the mob depicted on your equipped card (requires `allium.tradingcards.morph`).
- `/frame <type>` — Apply custom lore frame borders to items (requires `allium.tradingcards.frame`).
