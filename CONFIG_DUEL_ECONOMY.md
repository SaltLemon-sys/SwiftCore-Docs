# Duel Economy Settings (`config.yml` → `duel-economy`)

This page documents the **`duel-economy`** section of `plugins/SwiftCore/config.yml` (lines 777–793). These settings reward or penalize players with **Vault money** or **PlayerPoints** during **1v1 duels** (queue, `/duel`, ranked).

**File:** `plugins/SwiftCore/config.yml`

**Messages:** `plugins/SwiftCore/messages.yml` → `economy-kill-reward`, `economy-death-penalty`, `economy-win-reward`, `economy-lose-penalty`

**Reload:** `/swiftcore reload config` reloads amounts and toggles via `EconomyManager.loadConfig()`. **Enabling for the first time or changing `mode` requires a server restart** (provider hook runs only at startup).

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `enabled` | boolean | `false` | Master switch for duel economy |
| `mode` | string | `"vault"` | `"vault"` or `"playerpoints"` |
| `on-kill.enabled` | boolean | `true` | Pay killer each round kill |
| `on-kill.amount` | number | `10` | Amount deposited to killer |
| `on-death.enabled` | boolean | `true` | Charge victim each round death |
| `on-death.amount` | number | `4` | Amount withdrawn from victim |
| `on-win.enabled` | boolean | `true` | Bonus when match ends (winner) |
| `on-win.amount` | number | `50` | Win payout |
| `on-lose.enabled` | boolean | `false` | Penalty when match ends (loser) |
| `on-lose.amount` | number | `0` | Loss charge |

---

## Default config

```yaml
# Duel Economy System
# mode: "vault" or "playerpoints"
duel-economy:
  enabled: false
  mode: "vault"
  on-kill:
    enabled: true
    amount: 10
  on-death:
    enabled: true
    amount: 4
  on-win:
    enabled: true
    amount: 50
  on-lose:
    enabled: false
    amount: 0
```

---

## Dependencies

| `mode` | Required plugins |
| --- | --- |
| `vault` | [Vault](https://www.spigotmc.org/resources/vault.34315/) + an economy provider (EssentialsX, CMI, etc.) |
| `playerpoints` | [PlayerPoints](https://www.spigotmc.org/resources/playerpoints.80745/) |

If the provider is missing at startup, SwiftCore logs a warning and **disables duel economy** (`enabled` effectively false until restart with a valid provider).

PlayerPoints amounts are cast to **integers** — fractional `amount` values are truncated.

---

## When rewards fire

```text
Duel match (player vs player)
        │
        ├─ Round kill / death
        │     ├─ Normal death → DuelManager.handlePlayerDeath()
        │     └─ Bridge/Bedwars void (before final death) → ArenaListener.handleDuelVoidKillCredit()
        │           → on-kill + on-death (may repeat per void fall in bridge)
        │
        └─ Match ends (BO1/BO3/etc.)
              → on-win (winner once)
              → on-lose (loser once, if enabled)
```

### Applies to

- Queue duels (unranked and ranked)
- Direct `/duel` requests
- Bridge/Bedwars void kill credit path

### Does **not** apply to

- **FFA** — no economy hooks
- **Bot duels** — no economy hooks
- **Party games** — separate system (`party.economy` for party **creation** cost only; see [Party Settings](CONFIG_PARTY_SETTINGS.md))

---

## Reward types

### `on-kill`

**When:** Each time a player gets a **round kill** in a duel (opponent dies and the round ends, or void kill credit in bridge/bedwars).

**Action:** Deposits `amount` to the killer (async). Sends `economy-kill-reward` with `%amount%`, `%victim%`, `%killer%`.

Skipped if `enabled: false`, master `enabled: false`, or `amount <= 0`.

### `on-death`

**When:** Same events as `on-kill`, applied to the **victim**.

**Action:** Withdraws `amount` from the victim. Sends `economy-death-penalty`.

No balance check in SwiftCore — Vault/PlayerPoints handle insufficient funds per provider rules.

### `on-win`

**When:** Once when the **full match** ends and a winner is declared.

**Action:** Deposits `amount` to the winner. Sends `economy-win-reward` with `%amount%`.

### `on-lose`

**When:** Once when the match ends, applied to the **loser** (if online).

**Action:** Withdraws `amount`. Sends `economy-lose-penalty`.

**Default:** disabled (`on-lose.enabled: false`) so losers are not charged unless you opt in.

---

## Multi-round example (BO3)

With defaults except `enabled: true`:

| Event | Killer | Victim |
| --- | --- | --- |
| Round 1 death | +10 | −4 |
| Round 2 death | +10 | −4 |
| Match win | +50 (winner) | — |
| Match loss | — | 0 (on-lose disabled) |

A player who wins 2–0 receives: **+10 +50 = +60** from kills/win (plus opponent death penalties on their side).

---

## Example configurations

**Standard coin rewards (Vault + Essentials):**

```yaml
duel-economy:
  enabled: true
  mode: "vault"
  on-kill:
    enabled: true
    amount: 10
  on-death:
    enabled: true
    amount: 5
  on-win:
    enabled: true
    amount: 100
  on-lose:
    enabled: false
    amount: 0
```

**Win-only (no per-kill drip):**

```yaml
duel-economy:
  enabled: true
  mode: "vault"
  on-kill:
    enabled: false
    amount: 0
  on-death:
    enabled: false
    amount: 0
  on-win:
    enabled: true
    amount: 250
  on-lose:
    enabled: true
    amount: 25
```

**PlayerPoints:**

```yaml
duel-economy:
  enabled: true
  mode: "playerpoints"
  on-win:
    enabled: true
    amount: 50
```

---

## Messages

Edit notification text in `messages.yml`, not `config.yml`:

```yaml
messages:
  economy-kill-reward:
    - '&a+&f%amount% &7coins &8(kill: &f%victim%&8)'
  economy-death-penalty:
    - '&c-&f%amount% &7coins &8(death)'
  economy-win-reward:
    - '&a+&f%amount% &7coins &6&lMATCH WIN!'
  economy-lose-penalty:
    - '&c-&f%amount% &7coins &7(match loss)'
```

Reload messages: `/swiftcore reload messages`.

---

## Reload behavior

| Change | `/swiftcore reload config` | Restart |
| --- | --- | --- |
| Amounts / per-event `enabled` | Yes | — |
| Master `enabled: false` → `true` (first time) | **Unreliable** — hook not re-run | **Required** |
| `mode` change | **No** — provider not re-hooked | **Required** |
| Message text | `/swiftcore reload messages` | — |

`loadConfig()` updates cached values but **does not call `hookEconomy()`** again. If the server started with `enabled: false`, toggling to `true` via reload may show enabled in config but **deposits/withdrawals won't run** until restart.

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| No rewards at all | `enabled: false`, Vault/PlayerPoints missing, or hook failed at startup |
| Enabled after reload but still no money | Restart server (provider hook only at startup) |
| FFA kills don't pay | Expected — duel-economy is duels only |
| Bot duel kills don't pay | Expected — not wired |
| Bridge pays every void fall | `handleDuelVoidKillCredit` fires per void before round ends |
| Death penalty with no killer | Still charges victim; `%killer%` may be `Unknown` in messages |
| PlayerPoints wrong amount | Amounts must be whole numbers |
| Party create cost | Use `party.economy`, not `duel-economy` |

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel rounds, win/loss flow
- [Clan Settings](CONFIG_CLAN_SETTINGS.md) — clan points from tournament placements
- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) — each tournament fight uses DuelManager
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ranked matches use the same economy hooks
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — `party.economy` (party creation cost)
- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — preceding `arena` section in `config.yml`
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
