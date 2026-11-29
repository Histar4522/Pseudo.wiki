# Configuration (`config/pseudo.json`)

Pseudo stores its configuration at `config/pseudo.json` (created automatically with defaults on first launch).

When edited on disk, apply changes with `/pseudo config reload`. If the edited JSON or any regex/rule filter is invalid, Pseudo reports the error and keeps the previous valid configuration active.

## Default Configuration

```json
{
  "elevatedPermissionLevel": 2,
  "defaultAction": "REQUEST",
  "requestTimeoutSeconds": 300,
  "includeOpsAsSudoAdmins": true,
  "useFtbRanksIntegration": true,
  "sudoAdmins": [],
  "registerStandaloneAliases": false,
  "auditLogPath": "logs/pseudo-audit.log",
  "userAccess": {
    "mode": "ALL",
    "players": []
  },
  "commandFilter": {
    "mode": "BLACKLIST",
    "commands": []
  },
  "rateLimit": {
    "enabled": true,
    "cooldownSeconds": 3,
    "maxRequestsPerWindow": 10,
    "windowSeconds": 60,
    "bypassForSudoAdmins": true,
    "applyToAutoApproved": false
  },
  "bannedPlayers": [],
  "rules": []
}
```

## Field Reference

### Top-Level Fields

| Field | Type | Default | Range / Values | In-Game Editable | Description |
|---|---|---|---|---|---|
| `elevatedPermissionLevel` | `int` | `2` | `0..4` | Read-only (`get`) | Vanilla permission level granted when `/sudo` executes a command. |
| `defaultAction` | `string` | `"REQUEST"` | `REQUEST`, `AUTO_APPROVE`, `AUTO_REJECT` | Yes (`/pseudo config set`) | Fallback action when no enabled rule matches. |
| `requestTimeoutSeconds` | `int` | `300` | `>= 1` | Yes (`/pseudo config set`) | Seconds before an unreviewed pending request expires. |
| `includeOpsAsSudoAdmins` | `boolean` | `true` | `true` / `false` | Read-only (`get`) | Treat server OPs as Sudo Admins. |
| `useFtbRanksIntegration` | `boolean` | `true` | `true` / `false` | Read-only (`get`) | Enable FTB Ranks integration when `ftbranks` is installed. |
| `sudoAdmins` | `string[]` | `[]` | Player names, UUIDs, or `rank:<id>` | File-only | Explicit Sudo Admins in addition to console/RCON (and OPs if enabled). |
| `registerStandaloneAliases` | `boolean` | `false` | `true` / `false` | Read-only (`get`) | Also register root `/approve`, `/reject`, and `/inspect` aliases on command registration. |
| `auditLogPath` | `string` | `"logs/pseudo-audit.log"` | Non-blank path | Read-only (`get`) | Relative (from game directory) or absolute path for the audit log file. |

### `userAccess`

Controls which players can use `/sudo` (bans in `bannedPlayers` and FTB Ranks `pseudo.sudo` overrides still take precedence — see [[FTB Ranks and Mod API|FTB-Ranks-and-Mod-API]]).

- `mode`: `ALL`, `WHITELIST`, or `BLACKLIST`
- `players`: array of player usernames, UUID strings, or `rank:<ftbRankId>`

Managed in-game via `/pseudo config access ...`.

### `commandFilter`

Controls which root commands may be invoked via `/sudo`. Recursion (`sudo`) is always blocked regardless of mode.

- `mode`: `BLACKLIST` or `WHITELIST`
- `commands`: array of root command names (e.g. `["stop", "ban", "op"]`)

Managed in-game via `/pseudo filters ...`.

### `rateLimit`

Per-player cooldown and sliding-window throttling:

| Field | Default | Constraint | Description |
|---|---|---|---|
| `enabled` | `true` | `boolean` | Master toggle for rate limiting. |
| `cooldownSeconds` | `3` | `>= 0` | Minimum seconds between requests from the same player. |
| `maxRequestsPerWindow` | `10` | `>= 1` | Maximum requests allowed within `windowSeconds`. |
| `windowSeconds` | `60` | `>= 1` | Sliding window duration in seconds. |
| `bypassForSudoAdmins` | `true` | `boolean` | Allow Sudo Admins to bypass rate limits. |
| `applyToAutoApproved` | `false` | `boolean` | Whether commands matching an `AUTO_APPROVE` rule consume rate-limit quota. |

Managed in-game via `/pseudo config ratelimit ...`.

### `bannedPlayers`

Populated and removed automatically by `/pseudo ban` and `/pseudo pardon`:

```json
{
  "uuid": "11111111-2222-3333-4444-555555555555",
  "lastKnownName": "BadPlayer",
  "bannedBy": "Server",
  "bannedAt": "2026-11-29T12:00:00Z"
}
```
