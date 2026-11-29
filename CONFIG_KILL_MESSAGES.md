# Kill Messages Settings (`config.yml` → `kill-messages`)

This page documents the **`kill-messages`** section of `plugins/SwiftCore/config.yml` (lines 706–733). These are **private chat messages** sent to the killer and victim when a player dies during a **duel/match round** — not server-wide broadcasts.

**File:** `plugins/SwiftCore/config.yml`

**Scope:** Match deaths via `DuelManager.handlePlayerDeath()` only — not FFA, party games, or spectator chat.

**Related:** FFA uses `free-for-all.kill-death-title` ([FFA Settings](CONFIG_FFA_SETTINGS.md)). Kill sounds/effects are separate systems.

**Reload:** `KillMessageManager.cacheConfig()` runs at startup only — **restart** after changes (not wired to `/swiftcore reload config` or `reload killsound`).

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Master switch |
| `messages` | string list | 5 variants | Default kill lines (melee / unknown cause) |
| `by-crystal` | string list | — | Explosion deaths |
| `by-anchor` | string list | — | Config only — **not mapped** to damage cause (see below) |
| `by-bow` | string list | — | Projectile deaths |
| `by-void` | string list | — | Void deaths |
| `by-fire` | string list | — | Fire / fire tick |
| `by-lava` | string list | — | Lava / magma block |

---

## Default config

```yaml
kill-messages:
  enabled: true
  messages:
    - "&c%victim% &7was slain by &a%killer%"
    - "&c%victim% &7was destroyed by &a%killer%"
    - "&c%victim% &7was eliminated by &a%killer%"
    - "&c%victim% &7was defeated by &a%killer%"
    - "&c%victim% &7was obliterated by &a%killer%"
  by-crystal:
    - "&c%victim% &7was blown up by &a%killer%&7's crystal"
    - "&c%victim% &7was crystallized by &a%killer%"
  by-anchor:
    - "&c%victim% &7was anchored by &a%killer%"
    - "&c%victim% &7took a respawn anchor to the face from &a%killer%"
  by-bow:
    - "&c%victim% &7was shot by &a%killer%"
    - "&c%victim% &7was sniped by &a%killer%"
  by-void:
    - "&c%victim% &7fell into the void fleeing &a%killer%"
    - "&c%victim% &7was knocked into the void by &a%killer%"
  by-fire:
    - "&c%victim% &7was burned to death by &a%killer%"
    - "&c%victim% &7was roasted by &a%killer%"
  by-lava:
    - "&c%victim% &7tried to swim in lava while fighting &a%killer%"
    - "&c%victim% &7melted in lava because of &a%killer%"
```

---

## How it works

```text
Player dies in active Match
        │
        ▼
Read last damage cause (Bukkit DamageCause)
        │
        ▼
Map cause → kill-messages.by-* (or messages fallback)
        │
        ▼
Pick random line from list
        │
        ▼
Replace %victim%, %killer% → send to killer + victim privately
        (alongside round-won / round-lost titles from messages.yml)
```

One random message is chosen per death from the matching list. If that list is empty, **`messages`** is used. If everything is empty, a hardcoded default slain line is used.

---

## Placeholders

| Placeholder | Replaced with |
| --- | --- |
| `%victim%` | Victim name (or opponent display name if viewer has nick settings) |
| `%killer%` | Killer name (same display-name logic for the viewer) |

Color codes use `&` in config (converted to `§` in-game).

No other placeholders are supported in kill messages.

**Opponent display names:** When the viewer is in the match, `%killer%` / `%victim%` respect player opponent-nickname settings from the player settings system.

---

## Damage cause mapping

Bukkit `EntityDamageEvent.DamageCause` → config list:

| DamageCause | Config key |
| --- | --- |
| `BLOCK_EXPLOSION`, `ENTITY_EXPLOSION` | `by-crystal` |
| `PROJECTILE` | `by-bow` |
| `VOID` | `by-void` |
| `FIRE`, `FIRE_TICK` | `by-fire` |
| `LAVA`, `HOT_FLOOR` | `by-lava` |
| All other causes | `messages` |

### Notes

- **`by-bow`** also applies to any `PROJECTILE` kill (trident, snowball, etc.) — not bows only.
- **`by-crystal`** covers **all** explosions, including respawn anchors and TNT — not end crystals only.
- **`by-anchor`** is in default config but **not used** on normal match deaths. Explosion kills route to `by-crystal`. The API method `getKillMessageWithCustomCause(..., "anchor")` exists but is **not called** anywhere in the codebase.

### Custom `by-*` lists

You can add keys like `by-fall`:

```yaml
kill-messages:
  by-fall:
    - "&c%victim% &7 fell from a high place thanks to &a%killer%"
```

Custom keys are cached at startup, but they are **only used** if code calls `getKillMessageWithCustomCause` — standard match deaths will **not** pick them up. Fall damage uses the default `messages` list.

---

## `enabled`

When `false`, no kill message component is sent (round won/lost titles from `messages.yml` still apply).

```yaml
kill-messages:
  enabled: false
```

---

## Examples

### Minimal — one default line

```yaml
kill-messages:
  enabled: true
  messages:
    - "&c%victim% &7lost to &a%killer%"
  by-crystal: []
  by-bow: []
  by-void: []
  by-fire: []
  by-lava: []
```

Empty cause lists fall back to `messages`.

### Crystal-heavy UHC flavor

```yaml
kill-messages:
  messages:
    - "&c%victim% &7was outplayed by &a%killer%"
  by-crystal:
    - "&c%victim% &7was popped by &a%killer%"
    - "&c%victim% &7 ate &a%killer%&7's crystal"
  by-bow:
    - "&c%victim% &7was bowed by &a%killer%"
```

### Disable cause-specific (use defaults only)

Remove or empty all `by-*` lists — every kill uses random line from `messages`.

---

## What kill messages are not

| Feature | Kill messages | Instead use |
| --- | --- | --- |
| FFA kills | No | `free-for-all.kill-death-title` |
| Party game kills | No | `messages.yml` party templates |
| Global broadcast | No | Private to killer + victim only |
| Kill streak announce | No | `kill-streak` section (line 735+) |
| Kill sound | No | `killsound.yml` / KillSoundManager |

---

## Reload behavior

| Action | Reloads kill-messages? |
| --- | --- |
| `/swiftcore reload config` | **No** |
| `/swiftcore reload killsound` | **No** (different system) |
| Server restart | **Yes** |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| No kill message in duel | `enabled: true`; death inside active `Match` |
| Always default `messages` | Cause not in mapping table; or `by-*` list empty → fallback |
| Anchor lines never show | Expected — use `by-crystal` for anchor/explosion kills |
| Bow message on trident kill | `PROJECTILE` maps all to `by-bow` |
| Custom `by-fall` ignored | Not wired to damage causes without code changes |
| Wrong player name shown | Opponent nickname settings for match viewers |
| FFA has no messages | Kill messages are match-only |
| Config edit had no effect | Restart server |

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — round win/loss flow
- [FFA Settings](CONFIG_FFA_SETTINGS.md) — FFA kill/death titles
- `messages.yml` — `round-won`, `round-lost`, title templates
- `kill-streak` in `config.yml` (lines 735+) — streak announcements → [Kill Streak](CONFIG_KILL_STREAK.md)
