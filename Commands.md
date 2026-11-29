# Commands Reference

All `/pseudo` management commands (except `yank`, `cancel`, and player self-`inspect`) require **Sudo Admin** privileges (console/RCON, configured `sudoAdmins`, FTB Ranks `pseudo.admin`, or server OPs when `includeOpsAsSudoAdmins` is `true`).

---

## Player Commands

| Command | Description |
|---|---|
| `/sudo <command>` | Request elevated execution of `<command>` (or execute immediately if an `AUTO_APPROVE` rule matches). |
| `/pseudo yank` | Cancel your own active pending request. |
| `/pseudo cancel` | Alias for `/pseudo yank`. |
| `/pseudo inspect [target]` | Inspect your own active pending request (shows full command, full UUID, expiry countdown, and `[Cancel]`). |

> **Note:** Sudo-banned players still see `/sudo` in chat, receive zero tab-completion suggestions, and receive `"You have been banned from using sudo."` when running it.

---

## Request Resolution & Moderation

For `approve`, `reject`, and `inspect`, `[target]` accepts a full UUID, `#<uuid>`, unique prefix (`>= 4` chars), or requester username. Omitting `[target]` selects the **newest** active pending request.

| Command | Description |
|---|---|
| `/pseudo approve [target]` | Approve and execute the target (or newest) pending request at `elevatedPermissionLevel`. |
| `/pseudo reject [target] [reason]` | Reject the target (or newest) pending request with an optional reason. |
| `/pseudo inspect [target]` | Display full request details (UUID, player UUID, untruncated copyable command, expiry, matched rule, and action buttons). |
| `/pseudo list` | List all active pending requests ordered newest-first. |
| `/pseudo ban <player\|uuid>` | Ban a player from `/sudo` (cancels any active request they have and persists to `bannedPlayers`). |
| `/pseudo pardon <player\|uuid>` | Remove a player's `/sudo` ban and refresh their command tree. |
| `/pseudo test <player> <command>` | Dry-run access checks, command filter, rate limit, FTB Ranks, and rule matching without executing. |

### Optional Standalone Aliases

If `registerStandaloneAliases` is `true` in `config/pseudo.json`, the following root aliases are also registered:
- `/approve [target]`
- `/reject [target] [reason]`
- `/inspect [target]`

---

## Command Blacklist / Whitelist (`/pseudo filters`)

Controls `commandFilter` in `config/pseudo.json`. Changes persist immediately and refresh all online players' `/sudo` command trees. (`sudo` is always blocked.)

| Command | Description |
|---|---|
| `/pseudo filters` / `/pseudo filters info` | Show current mode (`BLACKLIST` or `WHITELIST`) and listed root commands. |
| `/pseudo filters mode <BLACKLIST\|WHITELIST>` | Switch command filtering mode. |
| `/pseudo filters add <command>` | Normalize to root command (strips leading `/`) and add to list. |
| `/pseudo filters remove <command>` | Remove a root command from list. |
| `/pseudo filters clear` | Clear all listed entries. |

---

## Automated Rules & Rule Filters (`/pseudo rules`)

New rules start **disabled** (`enabled = false`) so you can add filters before activating them. Filter indices are **1-based** (`1, 2, 3...`).

### Rule Lifecycle & Properties

| Command | Description |
|---|---|
| `/pseudo rules` / `/pseudo rules list` | List all rules ordered by evaluation priority (highest first). |
| `/pseudo rules info <ruleId>` | Show rule properties and 1-based indexed filters (hover/click-to-copy JSON). |
| `/pseudo rules create <ruleId> <AUTO_APPROVE\|AUTO_REJECT\|REQUEST> [priority]` | Create a disabled draft rule (default priority `0`). |
| `/pseudo rules delete <ruleId>` | Delete a rule by ID. |
| `/pseudo rules enable <ruleId>` | Enable a rule (warns if it has 0 filters, since 0 filters match every command). |
| `/pseudo rules disable <ruleId>` | Disable a rule. |
| `/pseudo rules set <ruleId> priority <int>` | Set rule priority (higher evaluates first). |
| `/pseudo rules set <ruleId> action <AUTO_APPROVE\|AUTO_REJECT\|REQUEST>` | Set rule action. |
| `/pseudo rules set <ruleId> silent <true\|false>` | Toggle whether `AUTO_APPROVE` / `AUTO_REJECT` / `REQUEST` suppresses admin broadcasts. |
| `/pseudo rules set <ruleId> matchMode <ALL\|ANY>` | Require all filters (`ALL`) or any filter (`ANY`). |
| `/pseudo rules set <ruleId> message <text>` | Set custom feedback message sent to the requester. |
| `/pseudo rules clearmessage <ruleId>` | Clear custom message. |

### Rule Filters (`/pseudo rules filters`)

| Command | Description |
|---|---|
| `/pseudo rules filters list <ruleId>` | List 1-based indexed filters for `<ruleId>`. |
| `/pseudo rules filters remove <ruleId> <index>` | Remove filter at 1-based `<index>`. |
| `/pseudo rules filters clear <ruleId>` | Clear all filters on `<ruleId>`. |
| `/pseudo rules filters set <ruleId> <index> json <jsonObject>` | Replace filter at `<index>` with validated raw JSON. |
| `/pseudo rules filters add <ruleId> literal <PREFIX\|EXACT\|CONTAINS> <command>` | Add a literal command filter. |
| `/pseudo rules filters add <ruleId> regex <pattern>` | Add a regex command filter (compiled & validated immediately). |
| `/pseudo rules filters add <ruleId> player name <name>` | Match player username. |
| `/pseudo rules filters add <ruleId> player uuid <uuid>` | Match player UUID. |
| `/pseudo rules filters add <ruleId> player tag <tag>` | Match scoreboard entity tag (requires player online). |
| `/pseudo rules filters add <ruleId> player team <team>` | Match scoreboard team name (requires player online). |
| `/pseudo rules filters add <ruleId> player gamemode <survival\|creative\|adventure\|spectator>` | Match game mode (requires player online). |
| `/pseudo rules filters add <ruleId> player minPermission <0..4>` | Match minimum vanilla permission level (requires player online). |
| `/pseudo rules filters add <ruleId> player minXp <level>` | Match minimum XP level (requires player online). |
| `/pseudo rules filters add <ruleId> ftbranks rank <rankId>` | Match FTB Ranks rank ID (requires player online). |
| `/pseudo rules filters add <ruleId> ftbranks minPower <int>` | Match minimum FTB Ranks power (requires player online). |
| `/pseudo rules filters add <ruleId> world dimension <dimensionId>` | Match dimension ID (e.g. `minecraft:overworld`). |
| `/pseudo rules filters add <ruleId> world weather <CLEAR\|RAIN\|THUNDER>` | Match current weather. |
| `/pseudo rules filters add <ruleId> world timeOfDay <DAY\|NIGHT>` | Match `DAY` (`0..12999`) or `NIGHT` (`13000..23999`). |
| `/pseudo rules filters add <ruleId> world difficulty <peaceful\|easy\|normal\|hard>` | Match world difficulty. |
| `/pseudo rules filters add <ruleId> json <jsonObject>` | Add any raw JSON filter (`all`, `any`, `not`, `negate`, `custom`, multi-field objects). |

---

## Configuration Commands (`/pseudo config`)

Sensitive settings (`elevatedPermissionLevel`, `includeOpsAsSudoAdmins`, `sudoAdmins`, `useFtbRanksIntegration`, `registerStandaloneAliases`, `auditLogPath`) are **read-only** in-game via `get`/`info` and must be edited in `config/pseudo.json`.

| Command | Description |
|---|---|
| `/pseudo config info` | Show configuration summary. |
| `/pseudo config reload` | Reload & validate `config/pseudo.json` from disk (preserves previous valid config on error). |
| `/pseudo config get <key>` | Read any scalar config field. |
| `/pseudo config set defaultAction <REQUEST\|AUTO_APPROVE\|AUTO_REJECT>` | Set fallback action when no rule matches. |
| `/pseudo config set requestTimeoutSeconds <seconds>` | Set request expiration timeout (`>= 1`). |
| `/pseudo config access [info]` | Show `userAccess` mode and entries. |
| `/pseudo config access mode <ALL\|WHITELIST\|BLACKLIST>` | Set player eligibility mode and refresh `/sudo` command trees. |
| `/pseudo config access add <player\|uuid\|rank:id>` | Add player or FTB rank (`rank:<id>`) to `userAccess.players`. |
| `/pseudo config access remove <entry>` | Remove entry from `userAccess.players`. |
| `/pseudo config access clear` | Clear `userAccess.players`. |
| `/pseudo config ratelimit [info]` | Show rate-limit settings. |
| `/pseudo config ratelimit set enabled <true\|false>` | Enable or disable rate limiting. |
| `/pseudo config ratelimit set cooldownSeconds <0..>` | Set minimum seconds between requests. |
| `/pseudo config ratelimit set maxRequestsPerWindow <1..>` | Set maximum requests per sliding window. |
| `/pseudo config ratelimit set windowSeconds <1..>` | Set sliding window duration in seconds. |
| `/pseudo config ratelimit set bypassForSudoAdmins <true\|false>` | Toggle rate-limit bypass for Sudo Admins. |
| `/pseudo config ratelimit set applyToAutoApproved <true\|false>` | Toggle whether `AUTO_APPROVE` rules count toward rate limits. |
