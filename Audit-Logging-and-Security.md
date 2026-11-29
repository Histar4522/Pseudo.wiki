# Audit Logging and Security

## Audit Log (`logs/pseudo-audit.log`)

Every security-relevant action is written with an ISO-8601 offset timestamp and flushed immediately to `auditLogPath` (default `logs/pseudo-audit.log`).

### Recorded Event Types

| Event | Trigger |
|---|---|
| `REQUEST_CREATED` | Player submits a `/sudo` command routed to `REQUEST`. |
| `AUTO_APPROVED` | Command auto-approved and executed by a rule (or fallback), with `success` and `result`. |
| `AUTO_REJECTED` | Command auto-rejected by a rule (or fallback). |
| `COMMAND_BLOCKED` | `/sudo` blocked by `bannedPlayers` (`banned`), `userAccess` (`user_access`), `commandFilter` (`command_filter`), or `rateLimit` (`rate_limited`). |
| `APPROVED` | Sudo Admin approves a pending request, with `success` and `result`. |
| `APPROVE_FAILED_OFFLINE` | Approval attempted while the requester was offline. |
| `REJECTED` | Sudo Admin rejects a pending request (or active request cancelled by `/pseudo ban`). |
| `YANKED` | Requester cancels their own request via `/pseudo yank` or `/pseudo cancel`. |
| `EXPIRED` | Pending request expires after `requestTimeoutSeconds`. |
| `PLAYER_BANNED` | Player added via `/pseudo ban`. |
| `PLAYER_PARDONED` | Ban removed via `/pseudo pardon`. |
| `CONFIG_RELOADED` | `/pseudo config reload` succeeds or fails. |
| `CONFIG_UPDATED` | In-game configuration mutation via `/pseudo filters`, `/pseudo rules`, or `/pseudo config`. |

---

## Security Design

- **Anti-Recursion Guard:** `sudo` is unconditionally rejected by `CommandAccessFilter.isCommandAllowed(...)`, even in `WHITELIST` mode, preventing `/sudo sudo ...` chains.
- **Sudo Ban Isolation:** Banned players keep `/sudo` in their command list (so it doesn't silently vanish), receive **zero** tab-completion suggestions, and get `"You have been banned from using sudo."` on every invocation.
- **One Active Request per Player & Atomic Claim:** `PendingRequestManager` enforces at most one unexpired request per player UUID and claims requests atomically so concurrent admin approvals/rejections can never execute a command twice.
- **Player Self-Inspect Scoping:** Non-admin players running `/pseudo inspect` can only view their own active pending request (without seeing internal rule IDs or admin buttons).
- **Sensitive Config File-Only Guard:** Privilege-defining and filesystem settings (`elevatedPermissionLevel`, `includeOpsAsSudoAdmins`, `sudoAdmins`, `useFtbRanksIntegration`, `registerStandaloneAliases`, `auditLogPath`) cannot be mutated via in-game commands — only inspected via `/pseudo config get` and edited directly in `config/pseudo.json`.
- **Transactional Config Writes:** In-game edits validate all constraints and compile the `RuleEngine` **before** writing atomically via a `.tmp` file + `ATOMIC_MOVE`.
