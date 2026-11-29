# Tablist Formatting and Sorting

Tablist settings are stored in `plugins/SwiftCore/tab.yml` and reload with
`/swiftcore reload tab`.

## Nametag name color

`tablist.tag-format.name-color` controls only the real player name rendered by
the scoreboard team. Prefix and suffix components keep their own colors.

```yaml
tablist:
  tag-format:
    prefix: "%swiftcore_tier_rank% "
    name-color: "<white>"
    suffix: "%luckperms_suffix%"
```

Named MiniMessage colors (such as `<white>`), legacy colors, and placeholders
that resolve to one of those colors are supported.

## Sorting modes

Sorting is enabled under the existing `group-sorting` section. Players with
equal sort values are always ordered by player name, case-insensitively, with
an exact-name fallback.

### LuckPerms weight (default)

This preserves the previous behavior: higher primary-group weight appears
first.

```yaml
tablist:
  group-sorting:
    enabled: true
    mode: luckperms-weight
```

### Configured group order

Groups appear in list order. Unlisted groups appear after listed groups.

```yaml
tablist:
  group-sorting:
    enabled: true
    mode: configured-groups
    groups:
      - owner
      - admin
      - moderator
      - default
```

### Placeholder value

The placeholder is resolved for each player. `type` accepts `numeric` or
`text`; `order` accepts `ascending`/`asc` or `descending`/`desc`. Invalid
numeric values sort after valid values.

```yaml
tablist:
  group-sorting:
    enabled: true
    mode: placeholder
    placeholder:
      value: "%player_ping%"
      type: numeric
      order: ascending
```

Text example:

```yaml
    mode: placeholder
    placeholder:
      value: "%player_world%"
      type: text
      order: descending
```
