# Clan Settings (`config.yml` → `clans`)

This page documents the **`clans`** section of `plugins/SwiftCore/config.yml` (lines 795–849). These settings control **clan size limits**, **invite expiry**, **blocked clan names**, and **clan point rewards** from duels, FFA, party games, and tournaments.

**File:** `plugins/SwiftCore/config.yml`

**Persistence:** Clans are stored in the database (`clans` table) — not in YAML. Created/edited via `/clan` commands.

**Reload:** `/swiftcore reload config` → `ClanManager.loadCachedConfig()` (all keys on this page reload live).

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `max-members` | int | `15` | Max players per clan |
| `invite-expire-time` | int (seconds) | `60` | How long `/clan join` invites last |
| `restricted-names` | string list | staff/admin/etc. | Blocked names (normalized, case-insensitive) |
| `restricted-patterns` | regex list | `.*admin.*` etc. | Blocked name patterns (case-insensitive) |
| `points.enabled` | boolean | `true` | Master switch for all clan point awards |
| `points.top-cache-seconds` | int | `30` | Cache duration for top-clan placeholders |
| `points.duel-win.*` | section | 10 pts | Match win (duels) |
| `points.duel-kill.*` | section | disabled, 2 | Round kill (duels) |
| `points.ffa-kill.*` | section | 3 pts | FFA kill |
| `points.party-win.*` | section | 5 pts | Party game win |
| `points.tournament-win.*` | int trio | 50/25/10 | 1st / 2nd / 3rd tournament placement |

---

## Default config

```yaml
clans:
  max-members: 15
  invite-expire-time: 60
  restricted-names:
    - admin
    - owner
    - staff
    - mod
    - moderator
    - helper
    - swiftcore
    - server
  restricted-patterns:
    - ".*admin.*"
    - ".*staff.*"
    - ".*owner.*"
  points:
    enabled: true
    top-cache-seconds: 30
    duel-win:
      enabled: true
      amount: 10
    duel-kill:
      enabled: false
      amount: 2
    ffa-kill:
      enabled: true
      amount: 3
    party-win:
      enabled: true
      amount: 5
    tournament-win:
      first: 50
      second: 25
      third: 10
```

---

## Clan system overview

```text
/clan create <name>  (3–16 chars, not restricted)
        │
        ▼
Leader invites → /clan invite <player>
        │
        ▼
Target joins within invite-expire-time → /clan join <clan>
        │
        ▼
Clan earns points from configured events → stored on clan row in DB
        │
        ▼
Placeholders (%swiftcore_clan_*%) + /clan list/info
```

**Commands:** `/clan create`, `disband`, `invite`, `join`, `leave`, `kick`, `info`, `list`, `chat`/`c`, `rename`

**Admin:** `/clan setpoints`, `/clan delete` (permission `swiftcore.clan.admin`)

**Tournament lock:** Most clan commands are blocked while in a tournament (except chat, info, list).

---

## `max-members`

**Type:** integer · **Default:** `15`

Maximum members per clan. Checked on **invite** and **join**. Existing members above a lowered limit are not auto-kicked.

```yaml
clans:
  max-members: 20
```

---

## `invite-expire-time`

**Type:** integer (seconds) · **Default:** `60`

After `/clan invite`, the target must `/clan join <clan>` within this window. Expired invites are removed when join is attempted.

Invites are **in-memory only** (not persisted across restart).

---

## `restricted-names`

**Type:** string list

Names blocked at **create** and **rename**. Comparison is **case-insensitive** after stripping:

- Legacy color codes (`&a`, `§c`)
- Hex colors (`&#RRGGBB`)
- Non-alphanumeric characters (except `_`)

So `&cAdmin` and `admin` both match the list entry `admin`.

---

## `restricted-patterns`

**Type:** string list (Java regex)

Additional block rules. Patterns compile with `Pattern.CASE_INSENSITIVE`. Invalid regex lines log a warning and are skipped.

Both the **raw name** and **normalized name** are tested.

**Example — block anything containing “mod”:**

```yaml
clans:
  restricted-patterns:
    - ".*mod.*"
    - ".*admin.*"
```

---

## Clan points

Points are added to the **player's clan** (if they are in one). Points persist in the database on the clan record.

Master switch: `points.enabled: false` disables **all** awards including tournament placements.

### Point sources

```text
Event                          Config path              Wired in code
─────────────────────────────────────────────────────────────────────
Duel match win                 points.duel-win          DuelManager (match end)
Duel round kill                points.duel-kill         DuelManager.handlePlayerDeath
FFA kill                       points.ffa-kill          FFAManager.handleDeath
Party game win                 points.party-win         PartyGameManager
Tournament 1st/2nd/3rd         points.tournament-win    TournamentManager
```

Each sub-source also has its own `enabled` flag (except tournament — only amounts, gated by master `points.enabled`).

**Amount `<= 0`:** Skipped (no award).

### `duel-win`

**Default:** enabled, 10 points.

Fires **once per match** when a duel winner is declared (BO1, BO3, ranked, unranked).

### `duel-kill`

**Default:** disabled, 2 points.

Fires on **round-ending duel deaths** via `handlePlayerDeath`. Does **not** fire on bridge/bedwars **void kill credit** (those respawn without ending the round).

### `ffa-kill`

**Default:** enabled, 3 points.

Fires when the killer is credited in `FFAManager.handleDeath`.

### `party-win`

**Default:** enabled, 5 points.

Fires for the **party game winner** when a party match ends.

### `tournament-win`

**Keys:** `first`, `second`, `third` (no per-placement `enabled` toggle)

Awarded to the **player UUIDs** placed 1st/2nd/3rd when a tournament ends. Points go to whichever clan that player belongs to (if any).

```yaml
clans:
  points:
    tournament-win:
      first: 100
      second: 50
      third: 25
```

---

## `top-cache-seconds`

**Type:** integer (seconds) · **Default:** `30`

How long the **top clans leaderboard** is cached for PlaceholderAPI lookups. Cache invalidates when points change (award/setpoints).

Internal cap: top list always ranks **at most 10 clans** by points.

---

## Placeholders

Requires PlaceholderAPI. Identifier: **`swiftcore`**.

| Placeholder | Returns |
| --- | --- |
| `%swiftcore_clan_name%` | Player's clan display name |
| `%swiftcore_clan_tag%` | `[ClanName]` (brackets only — see unwired note below) |
| `%swiftcore_clan_points%` | Clan point total |
| `%swiftcore_clan_members%` | Member count |
| `%swiftcore_clan_leader%` | Leader username |
| `%swiftcore_has_clan%` | `true` / `false` |
| `%swiftcore_clan_count%` | Total clans on server |
| `%swiftcore_clan_top_name_1%` … `_10%` | Top clan name by points |
| `%swiftcore_clan_top_points_1%` … `_10%` | Top clan points |
| `%swiftcore_clan_top_members_1%` … `_10%` | Top clan member count |
| `%swiftcore_clan_top_leader_1%` … `_10%` | Top clan leader name |

Positions above **10** return empty/`0`.

---

## Unwired / misleading items

| Item | Status |
| --- | --- |
| `%swiftcore_clan_color%` | Always returns **empty string** |
| `/clan setcolor` | Listed in `plugin.yml` usage but **no command handler** |
| `ClanManager.setClanColor()` | Exists but hardcodes `&7` — color system not finished |
| `%swiftcore_clan_tag%` | Config comment says “colored tag”; placeholder is plain `[Name]` without `displayColor` |
| Bridge/bedwars void kills | Duel **economy** may fire; **duel-kill clan points do not** |
| Bot duels | No clan point hooks |

---

## Example configurations

**Competitive ladder (win-focused):**

```yaml
clans:
  points:
    enabled: true
    duel-win:
      enabled: true
      amount: 25
    duel-kill:
      enabled: false
      amount: 0
    ffa-kill:
      enabled: true
      amount: 1
```

**Disable all point grinding:**

```yaml
clans:
  points:
    enabled: false
```

**Strict naming:**

```yaml
clans:
  restricted-names:
    - admin
    - staff
    - owner
    - mod
    - helper
    - swiftcore
    - server
    - youtube
    - yt
  restricted-patterns:
    - ".*admin.*"
    - ".*staff.*"
    - ".*(mod|helper).*"
```

---

## Reload behavior

| Key | `/swiftcore reload config` |
| --- | --- |
| All `clans.*` keys | Yes — `ClanManager.loadCachedConfig()` |
| Top cache | Cleared on reload (`lastTopCacheTime = 0`) |

Clan **data** (members, points, names) is unaffected by reload — only behavior settings update.

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| No points after duel win | Player not in a clan, `points.enabled: false`, or `duel-win.enabled: false` |
| Kill points in bridge void | Expected off — only round-ending deaths award `duel-kill` |
| FFA kill no points | Killer not in clan or `ffa-kill.enabled: false` |
| Invite expired | `invite-expire-time` elapsed; re-invite |
| Can't create clan name | Restricted list/pattern, length not 3–16, or name taken |
| Top placeholder stale | Wait `top-cache-seconds` or reload config |
| `/clan setcolor` unknown | Command not implemented |
| Tournament points missing | `points.enabled: false` or winners not in a clan |

---

## See also

- [Duel Economy Settings](CONFIG_DUEL_ECONOMY.md) — separate Vault/PlayerPoints rewards (not clan points)
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel win flow
- [Free For All Settings](CONFIG_FFA_SETTINGS.md) — FFA kill handling
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — party game wins
- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) — tournaments + `points.tournament-win`
- [Spectator, Team & Placeholders](CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md) — other `%swiftcore_*%` placeholders
