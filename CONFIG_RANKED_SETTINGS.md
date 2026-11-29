# Ranked Queue Settings (`config.yml` → `ranked`)

This page documents the **`ranked`** section of `plugins/SwiftCore/config.yml` (lines 535–580). These settings control **ranked queue only** — not normal duels, unranked queue, party games, or FFA.

**File:** `plugins/SwiftCore/config.yml`

**Related sections:** `tier-ranks` (master enable, starting ELO, tier names), `match.queue-default-rounds.ranked` (round overrides), `database/kitsrank.yml` (per-kit ELO tiers)

**See also:** [Tier Ranks](CONFIG_TIER_RANKS.md) — full tier ladder configuration · [Tier Commands](CONFIG_TIER_COMMANDS.md) — milestone rewards

**Reload:** Most ranked values are cached in `RankedManager` and `EloHistoryManager` at startup — **restart the server** after changing ELO/matchmaking/placement settings. `ranked.rounds` also reloads via `DuelManager.cacheConfig()` on `/swiftcore reload config` when used as the rounds fallback.

---

## Quick reference

| Key | Default | Purpose |
| --- | --- | --- |
| `elo-per-win` | `12` | Legacy fixed gain — **not used** in ranked match results |
| `elo-per-loss` | `12` | Legacy fixed loss — **not used** in ranked match results |
| `rounds` | `1` | Fallback ranked round count if `match.queue-default-rounds.ranked` unset |
| `placement-matches` | `5` | First N ranked matches use placement K-factor |
| `streak-points.*` | see below | Bonus/penalty on win/lose streaks |
| `elo.k-factor` | `32` | Normal ELO sensitivity |
| `elo.placement-k-factor` | `48` | Placement-match sensitivity |
| `elo.min-gain` / `max-gain` | `4` / `40` | Winner ELO delta clamps |
| `elo.min-loss` / `max-loss` | `4` / `40` | Loser ELO delta clamps |
| `elo-history.retention-days` | `30` | Days to keep ELO event history (API) |
| `matchmaking.search-range-start` | `150` | Initial allowed ELO difference |
| `matchmaking.search-range-expand-per-second` | `4` | Range growth per queue second |
| `matchmaking.search-range-max` | `450` | Maximum allowed ELO difference |

---

## How ranked ratings work

SwiftCore tracks **two rating layers** for ranked players:

```text
Per-kit ELO          Global ELO (display)
(kitsrank.yml)   →   average of configured kit ELOs
                     stored in player_ranked.tier_points
                     + ranked_wins / ranked_losses / matches_played
```

| Rating | Storage | Used for |
| --- | --- | --- |
| **Per-kit ELO** | `database/kitsrank.yml` + in-memory cache | Kit-specific tier display, kit delta after match |
| **Global ELO** | `player_ranked` table | Overall tier, stats, global delta after match |
| **Global display** | Average of per-kit points when kit tiers exist | Placeholders, `/ranked stats`, matchmaking |

After a ranked match ends:

1. **Kit ELO** — `calculateKitRatingUpdate()` → applied via `KitsRankManager.addPoints()`
2. **Global ELO** — `applyRankedResult()` → updates `player_ranked` wins/losses/streaks/points
3. **History** — both `global` and `kit` events recorded in `elo_rating_events` (if enabled)

Players see kit-tier change messages from the **kit** rating; global tier/stats update separately.

**Master switch:** Ranked queue is enabled when `tier-ranks.enable: true` (see upcoming tier-ranks doc). Ranked kits use the `tier<kitname>` kit variant (e.g. `tiernodebuff`).

---

## Ranked queue flow

```text
/ranked  or  /queue ranked <kit>
        │
        ▼
Join ranked queue (per kit)
        │
        ▼
Matchmaking: compare (global + kit ELO) / 2
             allowed diff = search-range-start
             + wait_seconds × search-range-expand-per-second
             (capped at search-range-max)
        │
        ▼
Match found → rounds from match.queue-default-rounds.ranked
              (fallback: ranked.rounds)
        │
        ▼
Fight → ELO update (advanced formula + streak bonuses)
        │
        ▼
Messages: ranked-elo-win/loss, ranked-stats, tier-up/down
```

Cross-server ranked uses the global queue; local matchmaking is skipped when Limbo cross-server is active.

---

## `elo-per-win` and `elo-per-loss`

```yaml
ranked:
  elo-per-win: 12
  elo-per-loss: 12
```

Listed for **legacy compatibility**. Ranked match results use the **`ranked.elo.*`** advanced formula via `applyRankedResult()` / `calculateKitRatingUpdate()` — these fixed values are **not applied** to queue matches.

The old `addWin()` / `addLoss()` methods that used fixed deltas are not called from the duel/ranked flow.

---

## `rounds`

```yaml
ranked:
  rounds: 1
```

Default number of rounds for ranked queue matches.

**Priority:** `match.queue-default-rounds.ranked.default` overrides this. Per-kit overrides under `match.queue-default-rounds.ranked.kits` take precedence over both.

```yaml
match:
  queue-default-rounds:
    ranked:
      default: 1
      kits:
        nodebuff: 3
        tiernodebuff: 3
```

If neither match section nor `ranked.rounds` is set, ranked matches default to **1 round**.

---

## `placement-matches`

```yaml
ranked:
  placement-matches: 5
```

Number of **global** ranked matches (`player_ranked.matches_played`) treated as placement. During placement:

- Uses `elo.placement-k-factor` instead of `elo.k-factor`
- Faster rating movement until placements are complete
- Shown in `/ranked stats` as `placements_remaining` placeholder

```yaml
ranked:
  placement-matches: 3
  elo:
    placement-k-factor: 64
```

Placement is based on **global** match count, not per-kit match count.

---

## `streak-points`

Extra ELO applied on top of the calculated delta when streak thresholds are met.

```yaml
ranked:
  streak-points:
    win-streak-extra-point: 2
    minimum-win-streak-needed: 5
    lose-streak-extra-loss: 2
    minimum-lose-streak-needed: 5
```

| Key | Description |
| --- | --- |
| `win-streak-extra-point` | Bonus ELO added to winner when win streak ≥ minimum |
| `minimum-win-streak-needed` | Win streak required (minimum 1) |
| `lose-streak-extra-loss` | Extra ELO removed from loser on lose streak |
| `minimum-lose-streak-needed` | Lose streak required (minimum 1) |

Set extra values to `0` to disable streak modifiers.

**Example — reward hot streaks:**

```yaml
ranked:
  streak-points:
    win-streak-extra-point: 5
    minimum-win-streak-needed: 3
    lose-streak-extra-loss: 0
    minimum-lose-streak-needed: 5
```

Streaks tracked in `player_ranked` (`win_streak`, `lose_streak`).

---

## `elo` (advanced formula)

Standard expected-score ELO with configurable K-factor and clamps.

```yaml
ranked:
  elo:
    k-factor: 32
    placement-k-factor: 48
    min-gain: 4
    max-gain: 40
    min-loss: 4
    max-loss: 40
```

| Key | Description |
| --- | --- |
| `k-factor` | Rating sensitivity after placements |
| `placement-k-factor` | Higher sensitivity during placement matches |
| `min-gain` | Minimum ELO a **winner** gains |
| `max-gain` | Maximum ELO a **winner** gains (upset vs stronger opponent) |
| `min-loss` | Minimum ELO a **loser** loses |
| `max-loss` | Maximum ELO a **loser** loses (losing to much weaker opponent) |

### How the delta is calculated

For each player vs opponent rating:

1. `expected = 1 / (1 + 10^((opponent - player) / 400))`
2. `raw = round(k × |score - expected|)` where `score = 1` (win) or `0` (loss)
3. Clamp `raw` between `min-gain`/`max-gain` (winner) or `min-loss`/`max-loss` (loser)
4. Add win-streak bonus or lose-streak penalty

**Beating a higher-rated opponent** → larger raw delta (up to `max-gain`).  
**Beating a lower-rated opponent** → smaller delta (down to `min-gain`).

**Example — slower ranked grind:**

```yaml
ranked:
  elo:
    k-factor: 24
    min-gain: 3
    max-gain: 28
    min-loss: 3
    max-loss: 28
```

**Example — volatile placements:**

```yaml
ranked:
  placement-matches: 10
  elo:
    k-factor: 28
    placement-k-factor: 56
```

---

## `elo-history`

```yaml
ranked:
  elo-history:
    retention-days: 30
```

Controls how long ranked ELO change events are kept in the `elo_rating_events` database table.

| Used by | Purpose |
| --- | --- |
| SwiftCore API | Player ELO history summaries, delta over N days |
| Automatic prune | Runs at most once per hour when new events are recorded |

Events store both **`global`** and **`kit`** scope per match. API queries cap at 365 days and 250 events per request regardless of retention.

```yaml
ranked:
  elo-history:
    retention-days: 90
```

---

## `matchmaking`

Controls how ranked queue pairs players by combined rating `(global ELO + kit ELO) / 2`.

```yaml
ranked:
  matchmaking:
    search-range-start: 150
    search-range-expand-per-second: 4
    search-range-max: 450
```

| Key | Description |
| --- | --- |
| `search-range-start` | Initial max ELO difference when joining queue |
| `search-range-expand-per-second` | Range widens by this amount each second waiting |
| `search-range-max` | Hard cap on allowed difference |

### Example

Player at **1000** ELO joins queue:

| Wait time | Allowed range | Can match |
| --- | --- | --- |
| 0s | ±150 | 850 – 1150 |
| 10s | ±150 + (10×4) = ±190 | 810 – 1190 |
| 30s | ±150 + (30×4) = ±270 | 730 – 1270 |
| 75s+ | capped at ±450 | 550 – 1450 |

When two players are both in queue, the **wider** of their two personal ranges is used. The algorithm picks the pair with the **smallest ELO difference** that fits.

**Example — strict matchmaking (longer queues):**

```yaml
ranked:
  matchmaking:
    search-range-start: 100
    search-range-expand-per-second: 2
    search-range-max: 250
```

**Example — fast queues (wider matches):**

```yaml
ranked:
  matchmaking:
    search-range-start: 200
    search-range-expand-per-second: 8
    search-range-max: 600
```

---

## Recommended presets

### Standard competitive

```yaml
ranked:
  rounds: 1
  placement-matches: 5
  streak-points:
    win-streak-extra-point: 2
    minimum-win-streak-needed: 5
    lose-streak-extra-loss: 2
    minimum-lose-streak-needed: 5
  elo:
    k-factor: 32
    placement-k-factor: 48
    min-gain: 4
    max-gain: 40
    min-loss: 4
    max-loss: 40
  matchmaking:
    search-range-start: 150
    search-range-expand-per-second: 4
    search-range-max: 450
```

### Best-of-3 ranked nodebuff

```yaml
ranked:
  rounds: 3

match:
  queue-default-rounds:
    ranked:
      default: 1
      kits:
        nodebuff: 3
```

### Low-population server (faster matches)

```yaml
ranked:
  matchmaking:
    search-range-start: 250
    search-range-expand-per-second: 10
    search-range-max: 800
  placement-matches: 3
  elo:
    placement-k-factor: 40
```

---

## Reload behavior

| Setting | `/swiftcore reload config` | Restart |
| --- | --- | --- |
| `ranked.rounds` (as fallback) | Yes* | — |
| `match.queue-default-rounds.ranked` | Yes | — |
| `elo.*`, `streak-points.*`, `placement-matches` | No | **Yes** |
| `matchmaking.*` | No | **Yes** |
| `elo-history.retention-days` | No | **Yes** |
| `tier-ranks.enable`, tiers, starting-tier | No | **Yes** |

\*When `match.queue-default-rounds.ranked.default` is absent, `DuelManager` falls back to `ranked.rounds`.

`RankedManager` stores all ELO/matchmaking fields as `final` in the constructor — there is no hot-reload path.

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Ranked queue disabled | `tier-ranks.enable: true` |
| Kit not in ranked queue | Ranked kit exists as `tier<name>`; kit permission |
| No match found | Queue population; tighten/loosen `matchmaking` ranges |
| High vs low ELO matched often | Raise `search-range-max` or lower `search-range-expand-per-second` |
| Long queue times | Increase `search-range-start` or `search-range-expand-per-second` |
| ELO not changing | Match must be flagged ranked; check database connectivity |
| Wrong round count | `match.queue-default-rounds.ranked` overrides `ranked.rounds` |
| Fixed ±12 ELO changes | Legacy keys ignored — tune `ranked.elo.*` instead |
| Config change had no effect | Restart server for ELO/matchmaking keys |
| Per-kit tier wrong | `database/kitsrank.yml` + `tier-ranks` kit sections |
| Hunter Troops / Color Party blocked | Kit guards block ranked queue for those modes |

---

## Commands & permissions

| Command | Description |
| --- | --- |
| `/ranked` | Open ranked queue GUI (if enabled) |
| `/ranked stats [player]` | Show ranked stats |
| `/ranked leave` | Leave ranked queue |
| `/queue ranked <kit>` | Join ranked queue for kit |

| Permission | Purpose |
| --- | --- |
| `swiftcore.ranked.stats.others` | View another player's ranked stats |
| Kit permissions | Required to queue each ranked kit |

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — `queue-default-rounds`, match-found, max fight duration
- [Duel Economy Settings](CONFIG_DUEL_ECONOMY.md) — ranked duels use the same kill/win payouts
- [GUI Settings](CONFIG_GUI_SETTINGS.md) — ranked queue GUI toggle
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md) — global ranked queue
- `tier-ranks` in `config.yml` (lines 597+) — tier names, starting ELO, enable switch → [Tier Ranks](CONFIG_TIER_RANKS.md)
- [Tier Commands](CONFIG_TIER_COMMANDS.md) — global ELO milestone rewards
- [Per-Kit Tiers](CONFIG_PER_KITS_TIER.md) — per-kit ladders and kit ELO
- [Kill Messages](CONFIG_KILL_MESSAGES.md) — duel round kill chat lines
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md) — not used for ranked queue
- `database/kitsrank.yml` — persisted per-kit ELO → [Per-Kit Tiers](CONFIG_PER_KITS_TIER.md)
