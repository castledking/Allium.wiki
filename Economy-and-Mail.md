# Economy & Mail

Allium ships a journaled, crash-safe economy engine alongside a full offline mail and item-gift system.

---

## Economy

### Storage & Vault
- Backed by a journaled SQLite (WAL `synchronous=FULL`) or MySQL/MariaDB ledger in `plugins/Allium/allium.db`.
- Set `economy.vault-provider-enabled: true` in `config.yml` to expose Allium as your server's Vault economy provider.
- Supports both standard Java usernames and Geyser/Floodgate `.`-prefixed Bedrock usernames across `/bal`, `/pay`, `/baltop`, `/eco`, and Vault lookups.

### Player & Admin Commands
- `/balance [player]` (`/bal`, `/money`) — View balance.
- `/baltop [page]` (`/balancetop`) — Paginated wealth leaderboard with total server currency.
- `/pay <player> <amount>` — Transfer funds (respects `/paytoggle` and `/payconfirm`).
- `/paytoggle` — Toggle accepting incoming payments.
- `/payconfirm` — Require explicit confirmation before sending payments.
- `/eco <give|take|set|reset|open> <player> [amount]` — Staff balance management (fully journaled).
- `/cheque <amount>` — Issue a signed, physical bank cheque redeemable by right-clicking.
- `/tax` & `/taxrefund` — Configurable transaction/wealth tax collection and refund audit history.
- `/worth [item]` & `/sell [hand|all|inventory|<item>]` — Sell items using `plugins/Allium/worth.yml` with permission-based multipliers (`allium.sell.multiplier.<tier>`).

---

## Offline Mail & Item Gifts (`/mail`)

Allium's mail module lets players send persistent text messages and physical item gifts to both online and offline players:

- `/mail read` — Read your inbox (text messages and pending item gifts).
- `/mail send <player> <message>` — Send text mail (supports optional economy fee in `config.yml`).
- `/mail sendgift <player>` — Attach items in a GUI and send them safely to an online or offline recipient.
- `/mail claim <id>` — Claim an attached item gift with atomic receipt recovery (prevents duplication or loss on crash).
- `/mail delete <id>` / `/mail clear` — Clean up your mailbox.

Mail retention, mailbox size limits, send rate limits, and optional per-send prices are configured under `mail:` in `plugins/Allium/config.yml`.
