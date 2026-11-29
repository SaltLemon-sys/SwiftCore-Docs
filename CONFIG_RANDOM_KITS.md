# Random Kit Profiles (`config.yml` → `random-kits`)

This page documents the **`random-kits`** section of `plugins/SwiftCore/config.yml` (lines 582–595). Random kit **profiles** are virtual kit names — when a player picks one, SwiftCore rolls a real kit from a pool and uses that kit for the duel, queue join, or party game.

**File:** `plugins/SwiftCore/config.yml`

**Reload:** `/swiftcore reload config` → `RandomKitManager.reload()`

**Not the same as:** `free-for-all.random-ffa` (random kit on FFA respawn) — see [FFA Settings](CONFIG_FFA_SETTINGS.md).

---

## Quick reference

| Key (per profile) | Type | Default | Purpose |
| --- | --- | --- | --- |
| `kitname` | string | YAML key name | Name players use in commands (`/duel randomkit`) |
| `enable` | boolean | `true` | Load this profile |
| `mode` | string | `exclude` | `exclude` = all kits minus list; `include` = only listed kits |
| `excluded-kits` | string list | — | Kits removed from pool (`exclude` mode) |
| `included-kits` | string list | — | Kits allowed in pool (`include` mode) |

---

## Default config

```yaml
random-kits:
  randomkit:
    kitname: "randomkit"
    enable: true
    mode: "exclude"
    excluded-kits:
      - tiernodebuff
      - tiergapple
  ufunkits:
    kitname: "ufunkits"
    enable: true
    mode: "include"
    included-kits:
      - tank
```

| Profile | Behavior |
| --- | --- |
| `randomkit` | Pick any non-tier kit except `tiernodebuff`, `tiergapple`, and other random profiles |
| `ufunkits` | Pick only from `tank` (if that kit exists) |

The **YAML key** (`randomkit`, `ufunkits`) is the config profile id. **`kitname`** is what commands and GUIs use — they can differ, but keeping them the same avoids confusion.

---

## How it works

```text
Player uses profile name (e.g. randomkit)
        │
        ▼
RandomKitManager.isRandomKit(name)? 
        │
        ├─ No  → normal kit flow
        │
        └─ Yes → selectRandomKit(profile)
                    │
                    ▼
                 Build eligible pool from mode + lists
                    │
                    ▼
                 Uniform random pick → real kit name
                    │
                    ▼
                 Duel / queue / party uses resolved kit
```

### Pool rules (always applied)

When building the eligible kit list:

1. **`tier*` kits are excluded** in `exclude` mode (and when `include` mode falls back to the default pool)
2. **Other random profiles** are never picked (prevents rolling `randomkit` inside `randomkit`)
3. **`exclude` mode** — all server kits minus `excluded-kits` (compared case-insensitively)
4. **`include` mode with `included-kits`** — only kits that **exist** in the kit manager and are listed (case-sensitive match to kit names)
5. **`include` mode with empty `included-kits`** — falls back to exclude-style pool using `excluded-kits`

If the pool is empty, selection returns `null` and the player sees a “no kits available” / kit-not-found message.

---

## Where random profiles are used

| Feature | When kit is rolled | Same kit for both players? |
| --- | --- | --- |
| `/duel <player> <profile>` | On duel send | Yes — one roll, both see it |
| `/queue <profile>` / queue GUI | **On queue join** | No — each player rolls their own kit and joins that kit’s queue |
| `/unranked <profile>` | On queue join | Same as queue |
| Party vs party | On challenge start | One roll per challenge |
| Queue matchmaking (`startQueueMatch`) | At match start if profile name still in queue | Yes — one roll for the match |
| **Ranked queue** | — | **Not supported** — use real `tier<kit>` names |
| **FFA** | — | Uses `free-for-all.random-ffa`, not this section |

**Queue note:** Clicking “Random Kit” in the unranked queue GUI runs `/queue randomkit`, which **immediately** picks a concrete kit (e.g. `nodebuff`) and adds you to **that** kit’s queue. Players only match others who rolled the same kit (or joined that kit directly).

---

## Profile fields

### `kitname`

The identifier checked by `isRandomKit()`. Use this in:

- `/duel <player> randomkit`
- `/queue randomkit`
- Queue GUI click commands
- Party vs party kit selection

```yaml
random-kits:
  my-random:
    kitname: "random"
    enable: true
    mode: "exclude"
    excluded-kits: []
```

Players use `/queue random`, not `/queue my-random`.

### `enable`

When `false`, the profile is not loaded and the `kitname` behaves like a normal (non-random) kit name.

### `mode: exclude`

Pick randomly from **all kits** except:

- Kits starting with `tier` (ranked variants)
- Kits in `excluded-kits`
- Other random profile `kitname` values

```yaml
random-kits:
  randomkit:
    kitname: "randomkit"
    enable: true
    mode: "exclude"
    excluded-kits:
      - bedwars
      - bridge
      - sumo
```

### `mode: include`

Pick randomly **only** from `included-kits` that exist on the server.

```yaml
random-kits:
  uhc-pool:
    kitname: "uhcrandom"
    enable: true
    mode: "include"
    included-kits:
      - nodebuff
      - gapple
      - builduhc
```

Kit names must match exactly how they are stored (usually lowercase, e.g. `nodebuff` not `NodeBuff`).

---

## Examples

### Broad random queue (exclude ranked/minigames)

```yaml
random-kits:
  randomkit:
    kitname: "randomkit"
    enable: true
    mode: "exclude"
    excluded-kits:
      - tiernodebuff
      - tiergapple
      - bedwars
      - bridge
      - tnttag
      - flowercrown
```

### Small curated pool

```yaml
random-kits:
  classic:
    kitname: "classic"
    enable: true
    mode: "include"
    included-kits:
      - nodebuff
      - gapple
      - sumo
```

### Disable default random without removing config

```yaml
random-kits:
  randomkit:
    kitname: "randomkit"
    enable: false
```

### Multiple profiles

You can define as many profiles as needed under `random-kits:` — each needs a unique `kitname`.

```yaml
random-kits:
  randomkit:
    kitname: "randomkit"
    enable: true
    mode: "exclude"
    excluded-kits: [tiernodebuff]
  potpvp:
    kitname: "potpvp"
    enable: true
    mode: "include"
    included-kits: [nodebuff, debuff, gapple]
```

---

## Open challenges

Open challenges can block random profiles via **[Open Challenge settings](CONFIG_OPEN_CHALLENGE.md)** (`miscellaneous/miscellaneous.yml`):

```yaml
open-challenge:
  allow-random-kits: true
```

When `false`, challenges using a random profile name are rejected.

---

## GUI & placeholders

`menus/unrankedqueue.yml` often references `randomkit` for queue/fight placeholders, e.g. `%swiftcore_in_queue_count_randomkit%`.

Because queue join **resolves** the profile to a real kit immediately, those placeholders count the literal queue name `randomkit` — which is usually **0**. Fight counts for `randomkit` similarly track matches stored under that kit name, not all random-queue activity. For accurate per-kit counts, use placeholders with the **resolved** kit name.

Sprite queue icons can map profiles in [spritequeue.yml](CONFIG_SPRITEQUEUE.md):

```yaml
randomkit: "random_kit"
```

---

## Reload behavior

| Action | Effect |
| --- | --- |
| `/swiftcore reload config` | Reloads all profiles from `random-kits` |
| `/swiftcore reload all` | Same |

No restart required. Existing queue/match state is unchanged; new joins use the updated pools.

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| “No kits available for random selection” | Pool empty — add kits, fix `included-kits`, or remove over-aggressive `excluded-kits` |
| `include` profile never picks a kit | Kit name spelling/case must match kit manager exactly |
| Ranked tier kit never rolled | `tier*` kits are excluded from random pools by design |
| Excluded kit still appears | Use base kit name (`nodebuff`), not `tiernodebuff`, in exclude lists for unranked pool |
| `/queue randomkit` puts me in one kit queue | Expected — random is resolved on join, not a shared “random queue” |
| Two queued random players don’t match | They rolled different kits; only same resolved kit queues match |
| Profile command does nothing | `enable: true` and `kitname` matches what you typed |
| Open challenge rejects random | [CONFIG_OPEN_CHALLENGE.md](CONFIG_OPEN_CHALLENGE.md) → `allow-random-kits` |
| FFA random kit | Configure `free-for-all.random-ffa`, not `random-kits` |

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — queue matchmaking, duel flow
- [GUI Settings](CONFIG_GUI_SETTINGS.md) — queue GUI
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ranked uses `tier*` kits, not random profiles
- [FFA Settings](CONFIG_FFA_SETTINGS.md) — `random-ffa` for arena respawn randomization
- [Open Challenge Settings](CONFIG_OPEN_CHALLENGE.md) — `/openchallenge` and `allow-random-kits`
