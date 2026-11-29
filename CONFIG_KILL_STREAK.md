# Kill Streak Settings (`config.yml` → `kill-streak`)

This page documents the **`kill-streak`** section of `plugins/SwiftCore/config.yml` (lines 735–755). Kill streaks track **consecutive kills without dying** (global stat) and can broadcast milestones or run reward commands to nearby players in the same fight context.

**File:** `plugins/SwiftCore/config.yml`

**Scope:** Duels/matches and **FFA** — not party games.

**Related:** [Kill Messages](CONFIG_KILL_MESSAGES.md) (private duel death lines), `%swiftcore_killstreak%` placeholder

**Reload:** `KillStreakManager.reload()` exists but is **not** wired to `/swiftcore reload config` — **restart** after changes.

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Master switch |
| `announce-on-every` | int | `5` | Broadcast every N kills (0 = disable interval) |
| `minimum-streak-end-message` | int | `5` | Min streak to announce when streak ends |
| `killstreak-message` | string | see config | Milestone broadcast template |
| `streak-end-message` | string | see config | Streak broken broadcast template |
| `specific-killstreak-commands.enabled` | boolean | `false` | Run commands at exact streak counts |
| `specific-killstreak-commands.<N>` | string list | — | Commands at streak N |
| `threshold` | int list | 5,10,15… | Always announce at these streak values |

---

## Default config

```yaml
kill-streak:
  enabled: true
  announce-on-every: 5
  minimum-streak-end-message: 5
  killstreak-message: "&6%player% &7is on a &c%streak% &7kill streak!"
  streak-end-message: "&6%killer% &7has ended &c%victim%'s &7kill streak of &c%streak% &7kills!"
  specific-killstreak-commands:
    enabled: false
    5:
      - "[console] give %player% diamond 1"
      - "[player] me is on fire with %streak% kills!"
    10:
      - "[console] give %player% emerald 3"
      - "[console] effect give %player% regeneration 30 1"
  threshold:
    - 5
    - 10
    - 15
    - 20
    - 30
    - 40
```

---

## How kill streaks work

```text
Player gets a kill (duel or FFA)
        │
        ▼
Global kill_streak + 1 (PlayerStats, persisted)
        │
        ▼
Announce?  streak in threshold[]  OR  streak % announce-on-every == 0
        │
        ├─ Yes → killstreak-message to relevant players
        └─ specific-killstreak-commands.enabled?
              └─ Exact streak key (5, 10, …) → run commands

Player dies
        │
        ▼
If ended streak >= minimum-streak-end-message
        └─ streak-end-message to relevant players
        │
        ▼
kill_streak reset to 0
```

**Global streak** — one counter across modes until you die. Per-kit kill streaks (`killstreak_<kit>` placeholders) are separate and do **not** trigger this system.

---

## Announce rules

A milestone message is sent when **either**:

1. Current streak is in the **`threshold`** list, **or**
2. `announce-on-every > 0` and `streak % announce-on-every == 0`

| Streak | threshold: [5,10,15…] | announce-on-every: 5 | Announces? |
| --- | --- | --- | --- |
| 5 | Yes | Yes | Yes |
| 7 | No | No (7 % 5 ≠ 0) | No |
| 10 | Yes | Yes | Yes |
| 15 | Yes | No (15 % 5 = 0) | Yes |

Set `announce-on-every: 0` to use **only** `threshold` milestones.

---

## Who sees broadcasts

Messages are **not** server-wide. Recipients (`getRelevantPlayers`):

| Context | Recipients |
| --- | --- |
| **FFA** | All players in the same FFA arena + spectators watching that arena |
| **Duel/match** | Both fighters + spectators in that match’s arena |
| Always | The player involved in the event (killer or victim) |

Lobby players not in that arena do not see streak messages.

---

## Message placeholders

### `killstreak-message`

| Placeholder | Value |
| --- | --- |
| `%player%` | Killer’s name |
| `%streak%` | Current kill streak count |

### `streak-end-message`

| Placeholder | Value |
| --- | --- |
| `%killer%` | Player who ended the streak (or `Unknown`) |
| `%victim%` | Player whose streak ended |
| `%streak%` | Streak length before reset |

Color codes use `&`.

---

## `specific-killstreak-commands`

Optional rewards when the killer reaches an **exact** streak number.

```yaml
specific-killstreak-commands:
  enabled: true
  5:
    - "[console] give %player% diamond 1"
  10:
    - "[console] give %player% emerald 3"
```

| Prefix | Runs as |
| --- | --- |
| `[console] <cmd>` | Console command |
| `[player] <cmd>` | Killer runs command (no `/`) |
| *(no prefix)* | Console command |

Placeholders: `%player%`, `%streak%`

**Note:** `threshold` controls **announcements**; numeric keys under `specific-killstreak-commands` control **commands**. They are independent — you can announce at 15 without commands, or command-only at 10 without listing 10 in `threshold`.

Commands run even when no milestone message is sent (if enabled and streak matches key).

---

## Where streaks increment

| Mode | Stats path | Kill streak |
| --- | --- | --- |
| Duel / queue match | `StatsManager.addKill()` | Yes |
| FFA | `StatsManager.addFfaKill()` | Yes |
| Party games | — | **No** |

Death in duel or FFA calls `addDeath` / `addFfaDeath` and resets the global streak.

---

## Placeholders

| Placeholder | Returns |
| --- | --- |
| `%swiftcore_killstreak%` | Global kill streak |
| `%swiftcore_killstreak_<kit>%` | Per-kit kill streak (stats only, not this broadcast system) |

---

## Examples

### Threshold-only (no every-5 spam)

```yaml
kill-streak:
  enabled: true
  announce-on-every: 0
  threshold:
    - 5
    - 10
    - 25
    - 50
```

### Every 3 kills + rewards at 10

```yaml
kill-streak:
  announce-on-every: 3
  threshold: []
  specific-killstreak-commands:
    enabled: true
    10:
      - "[console] give %player% diamond 5"
```

### Quiet streak ends

```yaml
kill-streak:
  minimum-streak-end-message: 10
```

Only streaks of 10+ announce when broken.

### Disable entirely

```yaml
kill-streak:
  enabled: false
```

---

## Reload behavior

| Action | Reloads kill-streak? |
| --- | --- |
| `/swiftcore reload config` | **No** |
| Server restart | **Yes** |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| No streak message | `enabled: true`; streak matches threshold or `announce-on-every` |
| Message at 7 but not in threshold | Expected unless `announce-on-every` divides 7 |
| Nobody in lobby sees it | By design — arena/match scoped only |
| Commands not running | `specific-killstreak-commands.enabled: true`; exact streak key exists |
| FFA streak works, duel doesn’t | Both supported — verify stats `addKill` path on match death |
| Party FFA no streaks | Party games don’t hook kill streak manager |
| Config change ignored | Restart server |
| Streak persists after reboot | Stored in `player_stats.kill_streak` database column |

---

## See also

- [Kill Messages](CONFIG_KILL_MESSAGES.md) — private duel kill chat
- [FFA Settings](CONFIG_FFA_SETTINGS.md) — FFA kills and death flow
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel round deaths
- `duel-economy` in `config.yml` — separate kill/death money rewards
