# Chat and Moderation

Allium replaces traditional text formatters with a modern, high-performance chat engine powered by **Kyori Adventure** and **MiniMessage**, complete with packet-level message deletion, isolated channels, and a modular filter suite.

---

## MiniMessage Formatting & Colors

Allium supports modern MiniMessage tags, legacy color codes (`&` / `§`), hex RGB codes (`&#RRGGBB`), and dynamic gradients.

### Gradients and Phases
- Simple gradient: `<gradient:#ff0000:#0000ff>This text is a gradient</gradient>`
- Animated phase gradients: `#phase-mm-g#` and `#-phase-mm-g#` can be referenced in player display names and tab lists to generate continuous color shifts across server ticks.

### Permissions Breakdown
Access to formatting is gated behind granular permission nodes:
- `chat.minimessage.color.<color>` — Allows specific named colors (e.g. `chat.minimessage.color.gold`).
- `chat.minimessage.color.*` — Full access to all named colors.
- `chat.minimessage.format.<tag>` — Allows specific decorators: `bold`, `italic`, `underline`, `strikethrough`, `obfuscated`, `reset`.
- `chat.minimessage.gradient` — Allows `<gradient>` tags.
- `chat.minimessage.rainbow` — Allows `<rainbow>` tags.
- `chat.minimessage.click` & `chat.minimessage.hover` — Allows interactive click/hover events in chat messages.
- `chat.placeholderapi` — Allows players to type and resolve PlaceholderAPI placeholders in public chat.

---

## Chat Channels

Allium provides built-in multi-channel support without requiring external chat plugins.

| Channel Command | Aliases | Target Audience | Description |
|---|---|---|---|
| `/global` | `/g` | Entire Server | Default global broadcast channel. |
| `/local` | `/l` | Nearby Players | Proximity-bounded local chat (configured via radius). |
| `/staffchat` | `/a` | Staff Members | Private administrative channel requiring `allium.staffchat`. |
| `/channel <name>` | `/ch` | Specific Channel | Switch active typing channel or join public channels. |

---

## Real-Time Message Deletion (`/deletemsg`)

Traditional Bukkit chat deletion typically clears the chat screen with empty lines. However, modern Minecraft clients (including Paper and fabric/forge modded clients) cache 100 or more message entries in their internal `ChatComponent` queue. Rescaling the GUI or scrolling immediately exposes deleted text.

### How Allium's Deletion Engine Works
1. **Packet Identification**: Every rendered chat line carries an invisible, zero-width identity component. This ID survives serialization, Adventure compaction, and InteractiveChat processing.
2. **Atomic Deletion State**: Captured packet copies share atomic state. If a message is deleted, subsequent replays or delayed deliveries are discarded immediately.
3. **Queue Eviction**: Upon running `/deletemsg <id>` (or clicking the trash icon via staff hover), Allium sends bounded whitespace packets (configured by `chat.deletion_resend.clear_lines`, bounded 100..4096) that safely evict the message from the client's internal memory buffer.
4. **Clean Reconstruction**: Allium immediately rebuilds the recipient's chat history from in-memory session records, omitting the deleted message and deduplicating formatting cleanly.

---

## Modular Protection Filters

Located in `plugins/Allium/chat/modules/`, each filter operates independently and can be toggled in `modules.yml`:

- **Anti-Chat-Flood** (`anti-chat-flood.yml`): Throttles rapid burst messaging from individual players.
- **Anti-Spam** (`spam-blocker.yml`): Prevents repetitive identical or highly similar text.
- **Cap-Limiter** (`cap-limiter.yml`): Automatically downcases excessive uppercase shout text.
- **Word/Phrase-Filter** (`word-phrase-filter.yml`): Regex-based blacklist with automatic censoring, staff notifications, or execution of punishment commands.
- **Link/Ad-Blocker** (`link-ad-blocker.yml`): Detects IP addresses and website URLs with bypass whitelists.
- **Anti-Relog-Spam** (`anti-relog-spam.yml`): Enforces cooldowns on players rapidly disconnecting and reconnecting.
- **Unicode-Filter** (`unicode-filter.yml`): Blocks unapproved unicode blocks, symbols, and zalgo characters.
- **Command-Spy** (`command-spy.yml`): Relays private commands (`/msg`, `/r`, `/pay`) to staff with `chat.channel.spy`.
- **Discord-Notifier** (`discord-notifier.yml`): Relays alerts, mentions, and infractions directly to Discord channels via DiscordSRV.
