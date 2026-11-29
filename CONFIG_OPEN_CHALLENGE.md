# Open Challenge (`miscellaneous.yml` → `open-challenge`)

This page documents the **`open-challenge`** section of `plugins/SwiftCore/miscellaneous/miscellaneous.yml` (lines 1–22). These settings control **`/openchallenge`** — a server-wide broadcast duel invite: one player posts a kit, others click to accept, and SwiftCore starts a normal 1v1 duel.

**File:** `plugins/SwiftCore/miscellaneous/miscellaneous.yml`

**Related:** `messages.yml` (`open-challenge-*` keys), `menus/playersettings.yml` (broadcast toggle)

**Reload:** `/swiftcore reload openchallenge` · also reloaded by `/swiftcore reload config` and `/swiftcore reload all`

**Implementation:** `org.lime.swiftCore.challenge.OpenChallengeManager`

---

## Quick reference

| Key | Type | Default | Unit |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | — |
| `permission` | string | `swiftcore.openchallenge` | create permission |
| `accept-permission` | string | `""` (empty) | accept permission; empty = everyone |
| `expire-seconds` | int | `60` | seconds |
| `rebroadcast-seconds` | int | `30` | seconds |
| `rounds` | int | `1` | duel rounds on accept |
| `allow-random-kits` | boolean | `true` | allow random kit profile names |

---

## Overview — challenge flow

```text
Challenger: /openchallenge <kit>
        │
        ├─ enabled? permission? kit valid? not busy? no active challenge?
        └─ Create challenge UUID + broadcast to online players
        │
        ├─ Immediate broadcast (messages.yml → open-challenge-broadcast)
        └─ Re-broadcast every rebroadcast-seconds until expired or accepted
        │
        ▼
Accepter: click [CLICK TO JOIN]  →  /openchallenge accept <uuid>
        │
        ├─ accept-permission? not busy? challenge still live?
        └─ DuelManager.acceptOpenChallenge → arena + startMatch
        │
        ▼
Normal duel (countdown, fence/cage, rounds from config)
```

**Command aliases:** `/openchallenge`, `/oc`

**Accept path:** Broadcast messages use a clickable component that runs `/openchallenge accept %challenge_id%`. Players can also run that command manually.

---

## Settings

### `enabled`

**Type:** boolean · **Default:** `true`

Master toggle. When `false`, creators get `open-challenge-disabled` from `messages.yml` and no challenges are posted.

---

### `permission`

**Type:** string · **Default:** `swiftcore.openchallenge`

Bukkit permission required to **create** a challenge. Checked only when non-blank; if you set this to an empty string, any player can create challenges.

Default permission in `plugin.yml` is granted to all players (`default: true`).

---

### `accept-permission`

**Type:** string · **Default:** `""` (empty)

Optional permission to **accept** challenges. When empty or blank, every player can accept (subject to “busy” checks). When set, accepters without it receive the generic `no-permission` message.

**Example — VIP-only accept:**

```yaml
open-challenge:
  accept-permission: "swiftcore.openchallenge.accept"
```

---

### `expire-seconds`

**Type:** integer · **Default:** `60` · **Minimum in code:** `1`

How long a challenge stays active before it is removed. When it expires:

- The challenge is deleted from memory.
- The owner receives `open-challenge-expired-owner` (if still online).
- Accepters see `open-challenge-expired` if they try to join late.

**Also acts as create cooldown:** After posting a challenge, the creator cannot post another until this challenge expires (or is accepted). Remaining seconds appear in `open-challenge-cooldown` as `%time%`.

There is **no separate cooldown key** in YAML — cooldown length equals `expire-seconds`.

---

### `rebroadcast-seconds`

**Type:** integer · **Default:** `30` · **Minimum in code:** `1`

After the initial broadcast on create, the same `open-challenge-broadcast` message is sent again every N seconds while the challenge is still open.

Stops when:

- Someone accepts the challenge, or
- `expire-seconds` elapses.

**Example:**

```yaml
open-challenge:
  expire-seconds: 120
  rebroadcast-seconds: 45
```

Challenge lives 2 minutes; server re-announces it at 45s and 90s after creation (plus the immediate first broadcast).

---

### `rounds`

**Type:** integer · **Default:** `1` · **Minimum in code:** `1`

Number of duel rounds used when a challenge is accepted. Passed to `DuelManager.startMatch` — same round semantics as a direct `/duel` accept (respects kit `first-to` / best-of rules from `config.yml` → `match`).

Players **cannot** pick rounds per challenge; this value is global.

**Example — always Bo3-style open challenges:**

```yaml
open-challenge:
  rounds: 3
```

Pair with `match.first-to: false` in `config.yml` for best-of-3 behavior.

---

### `allow-random-kits`

**Type:** boolean · **Default:** `true`

When `true`, challengers may use [random kit profile](CONFIG_RANDOM_KITS.md) names (e.g. `randomkit`) in `/openchallenge <profile>`. On accept, the profile is resolved to a concrete kit via `RandomKitManager.selectRandomKit`.

When `false`, random profile names are rejected with `open-challenge-kit-not-found`.

**Note:** Tab completion for `/openchallenge` only suggests normal kits from `KitManager.getKitNames()` — random profiles must be typed manually even when allowed.

---

## Who can create or accept

Both create and accept require the player to be in **default lobby state** (`isDefaultState`):

| Blocks create/accept when… |
| --- |
| Scoreboard state is not `DEFAULT` |
| In a duel, queue, ranked queue, or FFA |
| In a party or party game |
| In a tournament or event |
| Spectating |
| In kit editor |
| In a bot duel |

Additional checks on **create:**

- Kit exists (or random profile allowed).
- Kit permission for challenger (`checkKitPermission`).
- Hunter Troops / Color Party kit guards (addon-blocked kits).
- No other active open challenge from same player.

Additional checks on **accept:**

- Challenger still online and not busy.
- Both players pass kit permission and addon guards after random resolution.
- Available arena for the kit’s arena type.
- Cross-server duel transfer rules if `cross_server` is enabled.

---

## Broadcast visibility

Server broadcast lines come from **`messages.yml`** → `open-challenge-broadcast` (not from `miscellaneous.yml`).

Each online player can opt out via **player settings**:

- GUI: `menus/playersettings.yml` → `open-challenge-broadcast`
- Command: `/settings openchallengebroadcast on|off`

When disabled, that player does not receive challenge broadcasts (initial or rebroadcast).

---

## Examples

### Public hub — short-lived challenges

```yaml
open-challenge:
  enabled: true
  permission: "swiftcore.openchallenge"
  accept-permission: ""
  expire-seconds: 45
  rebroadcast-seconds: 20
  rounds: 1
  allow-random-kits: true
```

### Staff-only creation, ranked members can join

```yaml
open-challenge:
  enabled: true
  permission: "swiftcore.staff.openchallenge"
  accept-permission: "swiftcore.ranked"
  expire-seconds: 90
  rebroadcast-seconds: 30
  rounds: 1
  allow-random-kits: false
```

### Disable feature entirely

```yaml
open-challenge:
  enabled: false
```

---

## Reload behavior

| Command | Effect |
| --- | --- |
| `/swiftcore reload openchallenge` | Re-reads cached settings from `miscellaneous.yml` |
| `/swiftcore reload config` | Same (via `SwiftCore.reloadOpenChallenge()`) |
| `/swiftcore reload all` | Same |

**Active challenges are not cancelled on reload.** Timers and expiry started under old values continue; newly read settings apply to **new** challenges and to **accept** (e.g. updated `rounds`).

Broadcast text changes require `/swiftcore reload messages`.

---

## Unwired or misleading keys

None in this section — all seven keys are read and used by `OpenChallengeManager`.

**Related limitations (not YAML keys):**

| Behavior | Detail |
| --- | --- |
| Create cooldown | No dedicated key; tied to `expire-seconds` |
| Tab complete | Does not list random kit profiles |
| Round selection | No per-challenge round GUI; use `rounds` only |
| Ranked / economy | Open challenges start unranked duels (`startMatch(..., false, false)`) |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Command does nothing | `enabled: true`; player has `permission` |
| “Kit not found” for random | `allow-random-kits: true`; profile exists in `config.yml` → `random-kits` |
| “Cannot use while busy” | Player in queue, duel, party, FFA, etc. |
| Cooldown after one post | Wait until `expire-seconds` passes (or challenge accepted) |
| No server broadcast | `messages.yml` → `open-challenge-broadcast` not empty; viewers have broadcast setting **on** |
| Accept fails silently | Arena availability, kit permissions, cross-server config |
| Wrong round count | `rounds` here + `match.first-to` / `duel-max-rounds` in `config.yml` |
| Changes not applied | `/swiftcore reload openchallenge` |

---

## See also

- [Random Kit Profiles](CONFIG_RANDOM_KITS.md) — random profiles and `allow-random-kits`
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel countdown, rounds, match-found effects
- [Cross-Server Settings](CONFIG_CROSS_SERVER_SETTINGS.md) — duel transfer on accept
- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — arena availability per kit type
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — kit permissions and restricted kits
- `messages.yml` — all `open-challenge-*` player-facing text
- `menus/playersettings.yml` — per-player broadcast toggle
