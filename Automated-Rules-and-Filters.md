# Automated Rules and Filters

Before creating a pending approval request, Pseudo evaluates `rules` in `config/pseudo.json` to decide whether the `/sudo` command should be `AUTO_APPROVE`d, `AUTO_REJECT`ed, or sent for `REQUEST` review.

## Evaluation Order

1. Disabled rules (`"enabled": false`) are skipped.
2. Enabled rules are sorted by **`priority` descending** (highest numeric priority first).
3. Ties preserve declaration order in `rules`.
4. The **first** matching rule wins.
5. If no rule matches, `defaultAction` is used as the fallback.

## Rule Object Schema

```json
{
  "id": "builder-tp",
  "enabled": true,
  "priority": 50,
  "action": "AUTO_APPROVE",
  "silent": false,
  "message": "Teleported via builder rule.",
  "matchMode": "ALL",
  "filters": []
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `"rule-<n>"` | Unique identifier shown in audit logs and `/pseudo test`. |
| `enabled` | `boolean` | `true` | Only enabled rules are evaluated. (In-game `/pseudo rules create` starts rules with `false`.) |
| `priority` | `int` | `0` | Evaluation priority (higher runs first). |
| `action` | `string` | `"REQUEST"` | `AUTO_APPROVE`, `AUTO_REJECT`, or `REQUEST`. |
| `silent` | `boolean` | `false` | When `true`, skips broadcasting notifications to online Sudo Admins (audit log still records). |
| `message` | `string` | `null` | Custom feedback message shown to the player on `AUTO_APPROVE` / `AUTO_REJECT`. |
| `matchMode` | `string` | `"ALL"` | `ALL` (every filter must match) or `ANY` (at least one filter must match). An empty `filters` array always matches. |
| `filters` | `object[]` | `[]` | List of filter objects parsed by `RuleFilterRegistry`. |

---

## Filter Types

Every filter object requires a `"type"` field and supports an optional `"negate": true` boolean to invert its result.

### 1. `literal`
Matches the normalized command string (leading `/` trimmed).

```json
{
  "type": "literal",
  "value": "tp @s",
  "match": "PREFIX",
  "caseSensitive": false
}
```

- `match`:
  - `PREFIX` *(default)*: matches at word boundary (`tp` matches `tp @s`, not `tps`). A trailing space in `value` requires an exact prefix with space.
  - `EXACT`: full normalized command equality.
  - `CONTAINS`: substring match.
- `caseSensitive`: `false` by default.

### 2. `regex`
Matches the normalized command string using Java `Pattern`.

```json
{
  "type": "regex",
  "pattern": "^give\\s+@s\\s+minecraft:(stone|dirt)(\\s+\\d+)?$",
  "caseSensitive": false,
  "fullMatch": false
}
```

- `fullMatch`: `false` uses `Matcher.find()`; `true` uses `Matcher.matches()`.
- `caseSensitive`: `false` enables `Pattern.CASE_INSENSITIVE`.

### 3. `player`
Matches requester identity and live player state (note: live fields require the player to be online; during offline `/pseudo test`, rules requiring live state safely return `false`).

```json
{
  "type": "player",
  "names": ["Alice", "Bob"],
  "uuids": ["11111111-2222-3333-4444-555555555555"],
  "tags": ["builder"],
  "teams": ["builders"],
  "gameModes": ["survival"],
  "minPermissionLevel": 0,
  "maxPermissionLevel": 2,
  "minExperienceLevel": 5,
  "ftbRanks": ["helper"],
  "minFtbRankPower": 10,
  "maxFtbRankPower": 100,
  "ftbPermissions": {
    "pseudo.rule.tp": true
  },
  "custom": {
    "modCustomKey": "value"
  }
}
```

Any omitted field is ignored; all specified fields must match.

### 4. `ftbranks`
Dedicated shorthand for FTB Ranks checks (requires at least one of `ranks`, `minPower`, `maxPower`, or `permissions`):

```json
{
  "type": "ftbranks",
  "ranks": ["moderator", "admin"],
  "minPower": 50,
  "maxPower": 200,
  "permissions": {
    "pseudo.rule.tp": true,
    "pseudo.tier": 2
  }
}
```

### 5. `world`
Matches the player's current server world state (requires player online):

```json
{
  "type": "world",
  "dimensions": ["minecraft:overworld"],
  "weather": ["CLEAR", "RAIN"],
  "timeOfDay": "DAY",
  "minDayTime": 0,
  "maxDayTime": 12000,
  "biomes": ["minecraft:plains"],
  "difficulty": ["normal"]
}
```

- `dimensions` and `biomes`: unqualified IDs default to `minecraft:` (e.g. `"overworld"` -> `"minecraft:overworld"`).
- `weather`: `CLEAR`, `RAIN`, `THUNDER`.
- `timeOfDay`: `DAY` (`0 <= dayTime < 13000`) or `NIGHT` (`13000 <= dayTime < 24000`).

### 6. Composite & Negation (`all`, `any`, `not`)

```json
{
  "type": "all",
  "filters": [
    { "type": "literal", "value": "stop", "match": "EXACT" },
    { "type": "not", "filter": { "type": "player", "names": ["Owner"] } }
  ]
}
```

- `all`: requires every child filter in `filters` to match.
- `any`: requires at least one child filter in `filters` to match.
- `not`: inverts a single child `filter` object.

---

## Testing Rules Safely

Use `/pseudo test <player> <command>` to dry-run rule evaluation, command filtering, user access, and rate limits without executing the command:

```text
/pseudo test Alice tp @s 0 64 0
```
