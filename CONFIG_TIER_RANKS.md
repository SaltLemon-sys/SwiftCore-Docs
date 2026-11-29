# Tier Ranks Settings (`config.yml` → `tier-ranks`)

This page documents the **`tier-ranks`** section of `plugins/SwiftCore/config.yml` (lines 597–642). These settings define the **global ranked tier ladder**: display names, ELO point ranges, the ranked master switch, and starting ELO for new players.

**File:** `plugins/SwiftCore/config.yml`

**Related:** [Ranked Settings](CONFIG_RANKED_SETTINGS.md) (ELO formula), `per-kits-tier` (lines 675+, per-kit ladders), `tier-commands` (reward commands on tier milestones)

**Reload:** `tier-ranks.enable` and `starting-tier` read live from config. **Tier names and ranges** are cached in `RankedManager` at startup — **restart** after changing `tiers`.

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `enable` | boolean | `true` | Master switch for ranked queue and tier placeholders |
| `starting-tier` | int | `1000` | Default ELO for new ranked players |
| `tiers.<id>.name` | string | — | Display name (supports `&` color codes) |
| `tiers.<id>.tier-range` | string | — | Inclusive ELO range `"min-max"` |

---

## Default ladder

```yaml
tier-ranks:
  enable: true
  starting-tier: 1000
  tiers:
    silver1:
      name: '&7Silver I'
      tier-range: 0-900
    silver2:
      name: '&7Silver II'
      tier-range: 901-930
    # ... gold, platinum, diamond, master, grandmaster ...
    grandmaster:
      name: '&dGrandmaster'
      tier-range: 2001-999999
```

Each tier id (`silver1`, `gold1`, etc.) is an internal key only — players see the **`name`** field.

---

## How tiers are used

```text
Global ELO (points)
        │
        ▼
Find first tier where min ≤ points ≤ max
        │
        ├─ Match found → return tier name (e.g. "&6Gold I")
        └─ No match     → "§7Unranked"

Ranked enabled? (tier-ranks.enable)
        │
        ├─ false → ranked queue blocked, placeholders show unranked
        └─ true  → normal ranked flow
```

### Global vs per-kit tiers

| System | Config | Used for |
| --- | --- | --- |
| **Global** | `tier-ranks` | Overall ELO display, global tier up/down, API global tier, progress in `/ranked stats` |
| **Per-kit** | `per-kits-tier` | `%swiftcore_tier_rank<kit>%`, kit-specific ranked display after matches |

When `per-kits-tier` is configured, **global display ELO** is the average of per-kit points, but **global tier names** still come from `tier-ranks` unless you rely on kit-specific placeholders.

See [Ranked Settings](CONFIG_RANKED_SETTINGS.md) for the dual-rating model.

---

## `enable`

**Type:** boolean · **Default:** `true`

Master switch for the ranked system.

When `false`:

- `/ranked` and `/queue ranked` show ranked disabled
- Sign ranked queues reject joins
- Placeholders like `%swiftcore_tier_rank%` return unranked / `0` ELO

When `true`, ranked queue and tier features work normally (still requires ranked kits like `tiernodebuff`).

```yaml
tier-ranks:
  enable: false
```

Read **live** from config on each check — no restart needed.

---

## `starting-tier`

**Type:** integer · **Default:** `1000`

ELO assigned to **new** players with no `player_ranked` database row. Also used as:

| Use | Behavior |
| --- | --- |
| New player creation | `tier_points` initialized to this value |
| `%swiftcore_tier_rank%` / `getTierName()` | Shows **§7Unranked** while global ELO `<= starting-tier` |
| KitsRankManager fallback | Default when per-kit starting tier not configured |

```yaml
tier-ranks:
  starting-tier: 1000
```

**Note:** `/ranked stats` uses `getTierNameByPoints()` directly, so a player at exactly `1000` may still show **Gold I** in stats (951–1000 range) while tablist/scoreboard placeholders show **Unranked** until they exceed `starting-tier`.

Read **live** from config — no restart needed for this key alone.

---

## `tiers`

Each entry defines one rank on the ladder.

```yaml
tiers:
  gold1:
    name: '&6Gold I'
    tier-range: 951-1000
```

| Field | Description |
| --- | --- |
| `name` | Colored display name (`&` → color codes in-game) |
| `tier-range` | Inclusive range `"min-max"` (e.g. `951-1000`) |

### Range matching

- Points are matched against cached tiers loaded from config key order
- First tier where `points >= min AND points <= max` wins
- **Avoid overlapping ranges** — overlaps make results depend on config key order
- **Avoid gaps** — points outside all ranges display as **§7Unranked**

### Progress / next tier

SwiftCore calculates:

- **Current tier min** — lower bound of matched range
- **Next tier** — lowest tier whose `min` is greater than current points
- **Progress bar** — used in `/ranked stats` and ranked stat placeholders

---

## Placeholders & API

Global tier placeholders (require `tier-ranks.enable: true`):

| Placeholder | Returns |
| --- | --- |
| `%swiftcore_tier_rank%` | Global tier name (Unranked if ELO ≤ starting-tier) |
| `%swiftcore_tier_points%` | Global display ELO |
| `%swiftcore_overall_rank%` | Same as tier_rank |
| `%swiftcore_overall_elo%` | Same as tier_points |

Per-kit placeholders use **`per-kits-tier`**, not `tier-ranks`:

| Placeholder | Returns |
| --- | --- |
| `%swiftcore_tier_rank<kit>%` | Kit-specific tier name |
| `%swiftcore_tier_points<kit>%` | Kit-specific ELO |

SwiftCore API `getTierNameByPoints(int)` maps global points through `tier-ranks.tiers`.

---

## Tier-up / tier-down feedback

When global ELO changes after a ranked match:

- Old and new tier names are compared via `getTierNameByPoints()`
- Tier change → `ranked-tier-up-title` / `ranked-tier-down-title` in `messages.yml`
- `TierCommandsManager` may run rewards from **`tier-commands`** (separate section) when point thresholds are crossed

Kit tier changes use per-kit tier config and per-kit tier commands when configured. Global **`tier-commands`** rewards are documented in [Tier Commands](CONFIG_TIER_COMMANDS.md).

---

## Example presets

### Standard competitive ladder (default)

Keep contiguous ranges from `0` to a high cap:

```yaml
tier-ranks:
  enable: true
  starting-tier: 1000
  tiers:
    silver1:
      name: '&7Silver I'
      tier-range: 0-900
    gold1:
      name: '&6Gold I'
      tier-range: 901-1000
    platinum1:
      name: '&bPlatinum I'
      tier-range: 1001-1200
    diamond1:
      name: '&3Diamond I'
      tier-range: 1201-1500
    master:
      name: '&5Master'
      tier-range: 1501-999999
```

### Lower starting ELO (visible rank from first match)

```yaml
tier-ranks:
  starting-tier: 900
  tiers:
    silver1:
      name: '&7Silver I'
      tier-range: 0-899
    gold1:
      name: '&6Gold I'
      tier-range: 900-1000
```

With `starting-tier: 900`, placeholders show a real tier once the player wins ELO above 900.

### Minimal ladder

```yaml
tier-ranks:
  enable: true
  starting-tier: 1000
  tiers:
    bronze:
      name: '&8Bronze'
      tier-range: 0-1199
    silver:
      name: '&7Silver'
      tier-range: 1200-1599
    gold:
      name: '&6Gold'
      tier-range: 1600-999999
```

---

## Staff commands

| Command | Notes |
| --- | --- |
| `/swiftcore setpoints <player> <amount>` | Set global ranked points directly |
| `/swiftcore addpoints` / `removepoints` | Adjust global ELO |
| `/swiftcore resetrank <player>` | Reset ranked progress |
| `/swiftcore rank set <player> <tier>` | **Broken config path** — reads `ranked.tiers.<tier>.min` which is **not in default config**. Use `setpoints` with a value from `tier-range` instead. |

To set a player to Gold I minimum: `/swiftcore setpoints PlayerName 951`

---

## Reload behavior

| Key | `/swiftcore reload config` | Restart |
| --- | --- | --- |
| `enable` | Yes (live) | — |
| `starting-tier` | Yes (live for new logic reads) | — |
| `tiers` (names/ranges) | **No** | **Yes** — `RankedManager` tier cache |

`per-kits-tier` changes require restart for `KitsRankManager` cache (not reloaded on config reload).

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Ranked queue disabled | `tier-ranks.enable: true` |
| Everyone shows Unranked in tab | ELO ≤ `starting-tier`; win a match to rise above it |
| Stats show tier but placeholder Unranked | Expected — different code paths (see `starting-tier` note) |
| Wrong tier for ELO | Overlapping ranges; gap in `tier-range` coverage |
| Tier name not updating after config edit | Restart server |
| `/swiftcore rank set` invalid tier | Use `setpoints` — `ranked.tiers.*` not in config |
| Kit tier wrong | Configure `per-kits-tier`, not `tier-ranks` |
| Grandmaster never reached | Extend top tier `tier-range` max (e.g. `999999`) |

---

## See also

- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ELO gains, matchmaking, placements
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md)
- [GUI Settings](CONFIG_GUI_SETTINGS.md) — ranked queue GUI
- `tier-commands` in `config.yml` (lines 644+) — console commands on tier milestones → [Tier Commands](CONFIG_TIER_COMMANDS.md)
- `per-kits-tier` in `config.yml` (lines 675+) — per-kit tier ladders → [Per-Kit Tiers](CONFIG_PER_KITS_TIER.md)
- `database/kitsrank.yml` — persisted per-kit ELO values
