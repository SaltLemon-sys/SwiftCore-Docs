# Tier Commands Settings (`config.yml` → `tier-commands`)

This page documents the **`tier-commands`** section of `plugins/SwiftCore/config.yml` (lines 644–673). These are **global ranked reward milestones** — console commands run when a player's **global ELO** crosses a configured point threshold.

**File:** `plugins/SwiftCore/config.yml`

**Related:** [Tier Ranks](CONFIG_TIER_RANKS.md) (tier display names), [Ranked Settings](CONFIG_RANKED_SETTINGS.md) (ELO changes), `per-kits-tier` (separate per-kit `command` field — not this section)

**Persistence:** One-time rewards tracked in `plugins/SwiftCore/tier_commands_data.yml`

---

## Quick reference

| Key (per entry) | Type | Default | Purpose |
| --- | --- | --- | --- |
| `tier` | int | `0` | ELO threshold; reward fires when points cross **up** to this value |
| `one-time` | boolean | `true` | Run only once per player per entry |
| `commands` | string list | — | Console commands (`%player%` placeholder) |

The YAML **key** (`silver2`, `gold1`, …) is an internal id. Display name in the reward message comes from matching **`tier-ranks.tiers.<key>.name`**.

---

## Default config

```yaml
tier-commands:
  silver2:
    one-time: true
    tier: 900
    commands:
      - "give %player% diamond 1"
  gold1:
    one-time: true
    tier: 950
    commands:
      - "give %player% emerald 2"
      - "eco give %player% 100"
  platinum1:
    one-time: true
    tier: 1100
    commands:
      - "give %player% diamond 5"
      - "eco give %player% 500"
  diamond1:
    one-time: true
    tier: 1400
    commands:
      - "give %player% diamond 10"
      - "eco give %player% 1000"
  master:
    one-time: true
    tier: 1700
    commands:
      - "give %player% netherite_ingot 1"
      - "eco give %player% 2500"
```

---

## How it works

```text
Global ELO changes (oldPoints → newPoints)
        │
        ▼
For each tier-commands entry:
  newPoints >= tier  AND  oldPoints < tier ?
        │
        ├─ No  → skip
        │
        └─ Yes → one-time already executed for this player?
                    │
                    ├─ Yes (one-time: true) → skip
                    └─ No  → run commands as console, notify player
```

### Trigger condition

Rewards fire when ELO **crosses upward** through a threshold:

- `newPoints >= tier` **and** `oldPoints < tier`

Examples:

| oldPoints | newPoints | tier: 950 | Fires? |
| --- | --- | --- | --- |
| 940 | 955 | gold1 | Yes |
| 960 | 970 | gold1 | No (already above) |
| 960 | 940 | gold1 | No (moving down) |

### Command execution

- Commands run as **console** (`Bukkit.dispatchCommand`)
- `%player%` → online player name
- Multiple commands run in order on the main thread
- Player sees a built-in **"Tier Reward Unlocked!"** chat header plus the tier display name from `tier-ranks`

```yaml
commands:
  - "give %player% diamond 5"
  - "eco give %player% 500"
  - "lp user %player% permission set some.perm true"
```

---

## `one-time`

**Type:** boolean · **Default:** `true`

When `true`, each entry id (`silver2`, `gold1`, …) runs **at most once** per player. Completed ids are stored in `tier_commands_data.yml`:

```yaml
players:
  <uuid>:
    executed:
      - gold1
      - platinum1
```

When `false`, the reward runs **every time** the player crosses that threshold from below (e.g. after dropping ELO and climbing back).

---

## Aligning with `tier-ranks`

Entry keys often match `tier-ranks.tiers` ids for clarity, but the trigger uses the numeric **`tier`** field, not the tier-range directly.

| tier-commands key | `tier` threshold | tier-ranks range (default) |
| --- | --- | --- |
| `silver2` | 900 | Silver II: 901–930 |
| `gold1` | 950 | Gold I: 951–1000 |
| `platinum1` | 1100 | Platinum I: 1101–1200 |
| `diamond1` | 1400 | Diamond I: 1401–1500 |
| `master` | 1700 | Master: 1701–2000 |

Thresholds can differ from tier-range lower bounds — a player may get the **gold1** reward at 950 ELO while the Gold I **name** applies at 951+.

**Tip:** Set `tier` to the **minimum** of the matching `tier-range` if you want rewards exactly when the displayed rank changes.

---

## When tier-commands run

| Source | Tier commands execute? |
| --- | --- |
| `/swiftcore setpoints` / `addpoints` / `removepoints` | **Yes** |
| Ranked queue match end (`applyRankedResult` with `sendTierChanges: false`) | **No** — global ELO updates but tier commands are skipped |
| Legacy `addWin()` / `addLoss()` on `RankedManager` | Yes, but **not used** by current ranked duel flow |

**Important:** After a normal ranked match, global ELO and tier **messages** for kit rating still apply, but **`tier-commands` rewards do not fire automatically** in the current codebase. If you need match-based global rewards, use per-kit commands in `per-kits-tier` (fires on kit ELO tier entry) or run rewards externally.

Kit-specific tier commands (`per-kits-tier` → `command` on each tier) **do** run when kit ELO enters a new tier range after ranked matches.

---

## Examples

### Reward at each major rank

```yaml
tier-commands:
  gold1:
    one-time: true
    tier: 951
    commands:
      - "give %player% golden_apple 8"
  platinum1:
    one-time: true
    tier: 1101
    commands:
      - "eco give %player% 1000"
```

### Repeatable season bonus

```yaml
tier-commands:
  season_master:
    one-time: false
    tier: 1701
    commands:
      - "broadcast &6%player% reached Master!"
```

### Single command only

```yaml
tier-commands:
  first_ranked:
    one-time: true
    tier: 1001
    commands:
      - "give %player% diamond 1"
```

---

## Reload behavior

| Setting | `/swiftcore reload config` |
| --- | --- |
| `tier-commands` entries | **Yes** — read live on next ELO change |
| `tier_commands_data.yml` | Unchanged — one-time history preserved |

No restart required for command list or threshold changes.

---

## Reset & troubleshooting

| Problem | Check |
| --- | --- |
| Reward never given after ranked win | Ranked matches skip `tier-commands` — use `setpoints` test or per-kit `command` |
| Reward not given on setpoints | `newPoints >= tier` and `oldPoints < tier`; player must be **online** |
| Reward already claimed | `one-time: true` + entry in `tier_commands_data.yml` |
| Wrong display name in message | Match tier-commands key to `tier-ranks.tiers.<key>.name` |
| Command fails silently | Check console for "Failed to execute tier command" warnings |
| Economy command fails | Vault / economy plugin installed; command syntax correct |
| Reset rank but no re-reward | `/swiftcore resetrank` does **not** clear `tier_commands_data.yml` — delete player entry manually or call `resetPlayerCommands` via plugin API |

### Testing

```
/swiftcore setpoints YourName 949
/swiftcore setpoints YourName 955
```

Should trigger the entry whose `tier` is crossed (e.g. `gold1` at 950).

---

## See also

- [Tier Ranks](CONFIG_TIER_RANKS.md) — tier names used in reward messages
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — how global ELO changes after matches
- `per-kits-tier` in `config.yml` — per-kit `command` on range entry (fires after ranked matches) → [Per-Kit Tiers](CONFIG_PER_KITS_TIER.md)
- `tier_commands_data.yml` — one-time execution tracking
