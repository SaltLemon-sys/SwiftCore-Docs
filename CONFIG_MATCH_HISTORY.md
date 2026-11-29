# Match History Settings (`config.yml` → `match-history`)

This page documents the **`match-history`** section of `plugins/SwiftCore/config.yml` (lines 1029–1059). These settings control **how many match records are kept per player** in the database and loaded into the history GUI.

**File:** `plugins/SwiftCore/config.yml`

**GUI layout:** `plugins/SwiftCore/menus/matchhistory.yml` (not `config.yml`)

**Database table:** `match_history` (winner, loser, kit, arena, ranked, date)

**Commands:** `/matchhistory [player]` · aliases: `/matches`, `/mh`

**Permission:** `swiftcore.matchhistory` (default: true)

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `cached-records` | int | `30` | Max records **stored and loaded** per player |

---

## Default config

```yaml
match-history:
  cached-records: 30
```

The comment block above this key (lines 1029–1057) documents commands, permissions, and GUI placeholders — those are **not** separate config keys.

---

## How match history works

```text
Match ends (duel / event fight / tournament fight)
        │
        ▼
saveMatch() → INSERT into match_history (async)
        │
        ▼
pruneOldRecords() — delete rows beyond cached-records for winner + loser
        │
        ▼
Invalidate in-memory cache for both players
        │
        ▼
/matchhistory [player] → load up to cached-records rows → paginated GUI
```

### What gets saved

| Source | When | `ranked` flag |
| --- | --- | --- |
| **Duels** (queue, `/duel`, ranked) | Full **match** end (not each round) | `true` if ranked match |
| **Events** | Each **fight** end | Always `false` |
| **Tournaments** | Each **elimination fight** | Always `false` |

**Not saved:** FFA kills, bot duels, party games (no `saveMatch` hooks).

**Duel quirk:** History is only written when **both winner and loser are online** at match end. If the loser already disconnected, the duel may not appear in history.

---

## `cached-records`

**Type:** integer · **Default:** `30`

Controls **three** behaviors:

1. **Database retention** — after each save, older rows for that player are **deleted** (keeps newest N only)
2. **GUI query limit** — `ORDER BY match_date DESC LIMIT N`
3. **Not** the Caffeine cache size — memory cache is separate (500 players, 10-minute expiry)

```yaml
match-history:
  cached-records: 50   # keep/load last 50 matches per player
```

**Set to `0`:** On each save, **all** history rows for both players are deleted (`pruneOldRecords` wipes the player). Use only if you intentionally disable persistent history.

**Higher values:** More DB storage; GUI pagination uses slots from `menus/matchhistory.yml` (`allowed-slots` = items per page).

---

## GUI configuration

Edit **`plugins/SwiftCore/menus/matchhistory.yml`**, not `config.yml`.

Reload: `/swiftcore reload matchhistory` (or `/swiftcore reload all`)

| Placeholder | Replaced with |
| --- | --- |
| `%player%` | Target player (GUI title) |
| `%opponent%` | Other fighter's name |
| `%kit%` | Kit name |
| `%arena%` | Arena name |
| `%date%` | Formatted date (`gui.date-format`) |
| `%ranked%` | `Ranked` or `Unranked` |
| `%result%` | `Win` or `Loss` (lore only) |
| `%page%` | Current page number (title) |

Win/loss appearance uses separate `match-item.win` and `match-item.loss` sections (material, name, lore).

---

## Cross-server

When limbo/Redis is enabled, `MatchHistorySync` publishes match ends so other servers **invalidate** cached history for winner/loser. Records are still stored on the server where the match ran.

See [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md) and [Cross-Server Settings](CONFIG_CROSS_SERVER_SETTINGS.md).

---

## Reload behavior

| Change | `/swiftcore reload config` | `/swiftcore reload matchhistory` | Restart |
| --- | --- | --- | --- |
| `cached-records` | **No** | — | **Yes** (read at `MatchHistoryManager` init) |
| GUI layout / items | — | **Yes** | — |

Existing DB rows are **not** re-pruned when you change `cached-records` until the next match save for that player.

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| No recent duel in history | Loser offline at match end; or bot/FFA/party (not tracked) |
| Old matches missing | `cached-records` prunes DB — only newest N kept |
| GUI looks wrong | Edit `menus/matchhistory.yml` + `/swiftcore reload matchhistory` |
| Change to `cached-records` ignored | Restart server |
| Tournament shows many entries | One row **per fight**, not per tournament |
| Can't view other player | `/matchhistory <name>` — offline names work if they've joined before |

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel match end flow
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ranked flag in history rows
- [Event Settings](CONFIG_EVENT_SETTINGS.md) — per-fight history in events
- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) — per-fight history in tournaments
- `menus/matchhistory.yml` — GUI customization
- [REST API Settings](CONFIG_API_SETTINGS.md) — HTTP API for match history and stats (next section)
