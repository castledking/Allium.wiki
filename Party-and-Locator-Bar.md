# Party and Locator Bar

> [!NOTE]
> Provided by the official **PartyLocator** addon (`Addon-PartyLocator-1.0.0.jar` in `plugins/Allium/addons/`). Configuration lives in `plugins/PartyLocator/config.yml` (migrated automatically from legacy `config.legacy.yml` on first start). Works with `/party` on all `1.20+` servers and enables the vanilla locator bar integration on `1.21.6+` with PacketEvents.

---

## 1. Party Management (`/party`)

The party system lets groups of players adventure together with dedicated communication and visibility benefits:

### Commands:
- `/party create <name>` — Creates a new party.
- `/party invite <player>` — Invites a player to join.
- `/party accept` / `/party deny` — Responds to incoming invitations.
- `/party leave` — Leaves the active party.
- `/party kick <player>` — Removes a member (leader only).
- `/party chat [message]` — Toggles or sends a message to party chat.

---

## 2. Proximity-Based Player Vanishing

On large survival servers, rendering hundreds of distant players wastes client FPS and network bandwidth.

Allium solves this with **PacketEvents-driven proximity vanishing**:
- In `config.yml`, `party-manager.show-non-party-members-radius` (default: 48 blocks) sets the visibility radius.
- Players farther than 48 blocks away from each other are automatically vanished from each other's clients via packet interception.
- **Party Exception**: Members of the same party **always remain visible** to each other regardless of world distance.
- **Staff Override**: If a staff member enters true `/vanish`, vanish takes absolute precedence and hides the staff member even from fellow party members.

---

## 3. The Locator Bar

The **Locator Bar** (`party-manager.party-locator-bar: true`) displays an in-game navigational compass on the player's BossBar or ActionBar:

```
[ N ─── NW ─── W ─── SW ─── S ─── SE ─── E ─── NE ]
                     ▲
                 [Steve: 42m]
```

- Tracks bearings and distances to party members.
- Provides real-time directional markers (e.g. indicating whether a party member is above, below, or behind you).
- Updates asynchronously without impacting server tick rates.
