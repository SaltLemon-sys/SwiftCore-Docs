# Party Settings (`config.yml` → `party`)

This page documents the **`party`** section of `plugins/SwiftCore/config.yml` (lines 456–532). These settings control party creation, size limits, invites/challenges, broadcast, game countdowns, disabled kits per mode, command blocking, and create/disband feedback.

**File:** `plugins/SwiftCore/config.yml`

**Related files:** `messages.yml` (party chat/broadcast/challenge text), `menus/rounds.yml` (round-selection GUI when enabled), party menu YAMLs (via `/swiftcore reload partymenus`)

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `countdown-time` | int (seconds) | `5` | Pre-fight countdown for party games |
| `allow-imbalance` | boolean | `false` | Allow uneven teams in Party vs Party globally |
| `imbalance-permission` | string | `swiftcore.party.imbalance` | Lets owners toggle imbalance per party |
| `titles` / `final-title` | list | 3-2-1 + FIGHT | Countdown title screens |
| `economy.create-costs` | boolean | `false` | Charge Vault economy to create a party |
| `economy.create-amount` | int | `20` | Cost when create-costs enabled |
| `party-gui` | boolean | `true` | Use GUI for manage/info/vsparty list |
| `default-max-size` | int | `8` | Default member cap |
| `ffa-spawn-radius` | double | `5.0` | Scatter radius for Party FFA spawns |
| `invite-expire-time` | int (seconds) | `60` | Private-party invite TTL |
| `challenge-expire-time` | int (seconds) | `120` | Party vs Party challenge TTL |
| `broadcast.enabled` | boolean | `true` | Auto-broadcast task for public parties |
| `broadcast.interval-seconds` | int | `60` | Auto-broadcast interval (min 10) |
| `broadcast-permission` | string | `swiftcore.party.broadcast` | Required to broadcast |
| `max-size-permissions` | list | tiers | Permission-based max party size |
| `party-info` | string list | template | Text `/party info` when GUI off |
| `max-display-limit` | int | `16` | Max member names shown in party-info |
| `limit-reached` | string | `&eAnd <more_members>...` | Overflow text for long member lists |
| `round-selection.enabled` | boolean | `false` | Open rounds GUI before starting games |
| `partyffa-disabled-kits` | list | — | Kits blocked in Party FFA |
| `partysplit-disabled-kits` | list | — | Kits blocked in Party Split |
| `partyvs-disabled-kits` | list | — | Kits blocked in Party vs Party |
| `disabled-commands` | list | duel/sc/swiftcore | Blocked while in any party |
| `sounds.*` | string | note sounds | Countdown, start, win, eliminate |
| `create.*` | section | — | Title/subtitle/actionbar/sound on create |
| `disband.*` | section | — | Confirm GUI + disband feedback |

---

## Party lifecycle overview

```text
/party create
        │
        ├─ economy.create-costs? → withdraw create-amount (Vault)
        └─ create.* feedback (title / actionbar / sound)
        │
/party invite | join | settings (public, broadcast, imbalance, max size)
        │
/party ffa | split | vsparty <owner> <kit>
        │
        ├─ round-selection.enabled? → menus/rounds.yml GUI
        └─ else → start with 1 round (split/vsparty) or default rounds (ffa)
        │
Countdown (party.countdown-time, titles, sounds)
        │
Fight → win/eliminate sounds → return to lobby / next round
```

**Party game modes**

| Mode | Command | Description |
| --- | --- | --- |
| **Party FFA** | `/party ffa <kit>` | All members free-for-all in one arena |
| **Party Split** | `/party split <kit>` | Owner assigns blue/red teams, then fight |
| **Party vs Party** | `/party vsparty <owner> <kit>` | Two parties fight; sizes must match unless imbalance allowed |

Minimum **2 members** required to start FFA or Split.

---

## `countdown-time`

**Type:** integer (seconds) · **Default:** `5`

Seconds of invulnerability/countdown before a party game round begins. Uses `party.titles` (one entry per second) and `party.final-title` at go-time, plus `party.sounds.countdown` / `start`.

Also cached in `MatchFoundEffects` for party-related match flows.

**Example — quick start:**

```yaml
party:
  countdown-time: 3
```

---

## `titles` and `final-title`

Same structure as FFA/match countdowns: a **list of maps** with `title` and `subtitle`. One list entry is shown per countdown second (index `countdown - i - 1`). `final-title` plays when the countdown reaches zero.

```yaml
party:
  titles:
    - title: ""
      subtitle: "&c➌"
    - title: ""
      subtitle: "&e➋"
    - title: ""
      subtitle: "&a➊"
  final-title:
    - title: "&a&lFIGHT!"
      subtitle: ""
```

Empty `title` or `subtitle` strings are skipped.

---

## Team imbalance (`allow-imbalance`, `imbalance-permission`)

**`allow-imbalance`** — When `true`, **Party vs Party** can start even if the two parties have different member counts.

**`imbalance-permission`** — When a player has this permission, the party settings GUI shows a toggle to allow imbalance **for that party only** (even if global `allow-imbalance` is `false`).

Party Split team picker also respects per-party imbalance when balancing blue/red.

```yaml
party:
  allow-imbalance: false
  imbalance-permission: "swiftcore.party.imbalance"
```

**Example — always allow uneven vs parties:**

```yaml
party:
  allow-imbalance: true
```

---

## `economy`

Vault integration for party creation (requires an economy plugin SwiftCore can hook).

```yaml
party:
  economy:
    create-costs: false
    create-amount: 20
```

| Key | Description |
| --- | --- |
| `create-costs` | If `true`, `/party create` withdraws money first |
| `create-amount` | Amount charged (insufficient balance → message from `messages.yml`) |

---

## `party-gui`

**Type:** boolean · **Default:** `true`

When `true`:

- `/party manage` opens the manage GUI
- `/party info` opens the party info GUI (member heads)
- `/party vsparty` without args opens the public party list GUI

When `false`, `/party info` falls back to **`party-info`** text lines, and manage/vsparty require direct commands.

---

## Party size (`default-max-size`, `max-size-permissions`)

New parties get `default-max-size` unless the owner has a matching permission tier. Tiers are sorted by **highest `max-size` first** — first matching permission wins.

```yaml
party:
  default-max-size: 8
  max-size-permissions:
    - permission: "swiftcore.party.size.20"
      max-size: 20
    - permission: "swiftcore.party.size.16"
      max-size: 16
    - permission: "swiftcore.party.size.12"
      max-size: 12
```

Owners can adjust max size in the party settings GUI (in steps of 2), capped by their permission tier.

---

## `ffa-spawn-radius`

**Type:** double (blocks) · **Default:** `5.0`

When **Party FFA** starts, members spawn at the arena spawn with a random X/Z offset within this radius (Y unchanged).

```yaml
party:
  ffa-spawn-radius: 8.0
```

---

## Invites and challenges

| Key | Default | Description |
| --- | --- | --- |
| `invite-expire-time` | `60` | Seconds before a private-party invite expires |
| `challenge-expire-time` | `120` | Seconds before a Party vs Party challenge expires |

Private parties require a valid invite to join. Public parties allow anyone to join until full.

**Note:** `invite-cooldown: 3000` appears in default `config.yml` but is **not read by Java code** — invite rate limiting is not implemented via this key.

---

## Broadcast

Two broadcast mechanisms:

1. **Auto-broadcast task** — Runs async on an interval for parties that are **public** and have **broadcasting** enabled in settings.
2. **Manual broadcast** — Owner triggers from party settings GUI (subject to optional cooldown).

```yaml
party:
  broadcast:
    enabled: true
    interval-seconds: 60
  broadcast-interval: 60   # legacy fallback; prefer broadcast.interval-seconds
  broadcast-permission: "swiftcore.party.broadcast"
```

| Key | Description |
| --- | --- |
| `broadcast.enabled` | Master switch for the auto-broadcast scheduler |
| `broadcast.interval-seconds` | Seconds between auto-broadcasts (minimum **10**) |
| `broadcast-interval` | Legacy key; used if `interval-seconds` missing |
| `broadcast-permission` | Empty string = everyone can broadcast; otherwise permission required |

Recipients must have **party broadcast notifications** enabled in player settings.

**Optional key (not in default snippet):** `broadcast-cooldown` (seconds, default `30`) — cooldown between **manual** broadcasts from the settings GUI.

Broadcast message text and click-to-join button live in **`messages.yml`** (`party-broadcast`, `party-broadcast-button`).

---

## `party-info`, `max-display-limit`, `limit-reached`

Used when **`party-gui: false`** and a player runs `/party info`.

```yaml
party:
  party-info:
    - '&eParty Info '
    - '&f'
    - ' &fLeader: &f<owner>'
    - ' &fMembers [<size>]: &f<members>'
  max-display-limit: 16
  limit-reached: '&eAnd <more_members> members more.'
```

| Placeholder | Replaced with |
| --- | --- |
| `<owner>` | Party owner name |
| `<size>` | Current member count |
| `<members>` | Comma-separated member names (up to `max-display-limit`) |
| `<more_members>` | Count of members not shown |

---

## `round-selection`

```yaml
party:
  round-selection:
    enabled: false
    options:
      - 1
      - 3
      - 5
```

| Key | Wired | Description |
| --- | --- | --- |
| `enabled` | Yes | If `true`, FFA/Split/VsParty open a round picker before starting |
| `options` | **No*** | Listed in config but **not used** by code |

\*When `enabled: true`, round choices come from **`plugins/SwiftCore/menus/rounds.yml`** (slots, materials, round counts). Reload with `/swiftcore reload rounds`.

When `enabled: false`, FFA/Split/VsParty default to **1 round** unless rounds are passed another way.

---

## Disabled kits per mode

Kit names are compared **case-insensitively**. Flower Crown kits are also hard-blocked in party games regardless of this list.

```yaml
party:
  partyffa-disabled-kits:
    - tank
  partysplit-disabled-kits:
    - tank
  partyvs-disabled-kits:
    - tank
```

Blocked kits show `party-kit-disabled` from `messages.yml`.

---

## `disabled-commands`

Commands blocked while the player is **in any party** (member or owner). Match is exact on the first token (e.g. `/duel`).

```yaml
party:
  disabled-commands:
    - '/duel'
    - '/sc'
    - '/swiftcore'
```

Players see `command-blocked-in-party` from `messages.yml`.

---

## `sounds`

```yaml
party:
  sounds:
    countdown: "BLOCK_NOTE_BLOCK_PLING"
    start: "BLOCK_NOTE_BLOCK_CHIME"
    win: "ENTITY_PLAYER_LEVELUP"
    eliminate: "ENTITY_VILLAGER_NO"
```

| Key | When played |
| --- | --- |
| `countdown` | Each countdown tick |
| `start` | Fight begins (after final title) |
| `win` | Player/team wins a party game round |
| `eliminate` | Player eliminated in party FFA / last standing modes |

Invalid sound names are ignored silently.

---

## `create` and `disband` feedback

### Create (`/party create`)

```yaml
party:
  create:
    title: "&5&lPARTY CREATED"
    subtitle: "&dYou are now the party leader!"
    actionbar: "&aParty created successfully!"
    sound: "ENTITY_PLAYER_LEVELUP"
```

Shown to the creator after a successful create (in addition to `party-created` message).

### Disband (`/party disband`)

```yaml
party:
  disband:
    confirm-gui: true
    title: "&c&lPARTY DISBANDED"
    subtitle: "&7The party has been disbanded"
    actionbar: "&cParty disbanded!"
    sound: "ENTITY_VILLAGER_NO"
```

| Key | Description |
| --- | --- |
| `confirm-gui` | If `true`, opens confirmation GUI before disbanding |
| `title` / `subtitle` / `actionbar` / `sound` | Sent to **all members** on disband |

---

## Recommended presets

### Large public party hub

```yaml
party:
  default-max-size: 12
  party-gui: true
  broadcast:
    enabled: true
    interval-seconds: 45
  ffa-spawn-radius: 6.0
```

### Competitive small parties (no GUI)

```yaml
party:
  party-gui: false
  default-max-size: 4
  round-selection:
    enabled: true
  countdown-time: 3
```

### Economy-gated parties

```yaml
party:
  economy:
    create-costs: true
    create-amount: 50
```

---

## Reload behavior

| Setting group | `/swiftcore reload config` | Notes |
| --- | --- | --- |
| `default-max-size`, `max-size-permissions`, `broadcast-permission` | Yes | `PartyManager.loadCachedConfig()` |
| `countdown-time` | Partial | Via `MatchFoundEffects.cacheConfig()` |
| `party-gui`, `round-selection.enabled`, `create`/`disband`, `economy`, `party-info`, `disabled-commands`, invite/challenge times | Yes | Read live from config |
| `titles`, `final-title`, `sounds`, disabled kits, `ffa-spawn-radius`, `allow-imbalance` | **No** | Cached in `PartyGameManager` at startup — **restart** |
| `broadcast.enabled`, `broadcast.interval-seconds` | **No** | Broadcast task started at startup — **restart** |
| Round selection GUI layout | `/swiftcore reload rounds` | `menus/rounds.yml` |
| Party menu layouts | `/swiftcore reload partymenus` | Separate menu YAML files |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Cannot start party game | At least 2 members; kit exists; kit not in disabled list |
| Vs party size mismatch | Enable `allow-imbalance` or owner toggle with `imbalance-permission` |
| Round GUI empty | `round-selection.enabled: true` and valid `menus/rounds.yml` |
| `round-selection.options` ignored | Use `menus/rounds.yml` instead |
| Broadcast not appearing | Party public + broadcasting on; recipient party notifications on; owner has `broadcast-permission` |
| Auto-broadcast interval unchanged after reload | Restart server |
| Countdown titles not updating after reload | Restart server (`PartyGameManager` cache) |
| `/duel` still works in party | Add exact command to `disabled-commands` with leading `/` |
| Create costs not working | Vault + economy plugin; `economy.create-costs: true` |
| Tank kit in party FFA | Remove from `partyffa-disabled-kits` if intentional |

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel countdowns, team colors used in party split
- [Duel Economy Settings](CONFIG_DUEL_ECONOMY.md) — duel rewards (separate from `party.economy` create cost)
- [Clan Settings](CONFIG_CLAN_SETTINGS.md) — `points.party-win` awards clan points
- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) — PARTY-type tournaments
- [Spectator, Team & Placeholders](CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md) — `team-settings` icons/colors in party games
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — kits disabled in party (e.g. flower crown)
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md) — cross-server party vs party transfer
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — cross-server ranked queue
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md) — party vs party kit roll
