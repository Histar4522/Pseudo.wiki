# Pseudo

**Pseudo** is a server-side Minecraft Forge (`1.20.1`) mod that lets players request elevated `/sudo <command>` execution with interactive Sudo Admin approval, automated rule evaluation, rate limiting, optional FTB Ranks integration, in-game rule/filter management, and structured audit logging.

It works on both **dedicated servers** and **integrated / LAN servers**.

## Key Features

- **Elevated `/sudo <command>` with Tab Completion:** Eligible non-OP players receive an elevated, command-filtered Brigadier command tree via Mixin so syntax hints and tab completion work seamlessly for allowed commands.
- **Interactive Approval Workflow:**
  - Online Sudo Admins receive chat notifications with truncated command previews, short copyable UUID v7 badges, and clickable `[Approve]` / `[Reject]` controls.
  - Requests use RFC 9562 **UUID v7** identifiers (time-ordered) and support lookup by full UUID, unique prefix (`>= 4` chars), or player name.
  - Both admins and players can inspect pending requests via `/pseudo inspect` (players can only inspect their own active request).
- **Automated Rules Engine:** Priority-ordered rules (`AUTO_APPROVE`, `AUTO_REJECT`, `REQUEST`) with `literal`, `regex`, `player`, `ftbranks`, `world`, and boolean composite (`all`, `any`, `not`) filters.
- **In-Game Config & Filter Management:** Manage command blacklists/whitelists (`/pseudo filters`), automated rules & filters (`/pseudo rules`), user access lists, and rate limits (`/pseudo config`) live without restarting.
- **Security & Rate Limiting:** Per-player cooldown + sliding-window rate limiter, `/pseudo ban` / `/pseudo pardon`, recursion guard (`sudo` cannot invoke `sudo`), and a dedicated flushed audit log (`logs/pseudo-audit.log`).
- **Soft FTB Ranks Support:** Optional integration when `ftbranks` is installed; zero hard dependency when absent.

## Requirements

- **Minecraft:** `1.20.1`
- **Forge:** `47.x` (`[47,)`)
- **Java:** `17`
- **Optional:** `ftbranks` (`[2001.1,)`)

## Quick Start

1. Drop the mod JAR into your server's `mods/` folder and start the server to generate `config/pseudo.json`.
2. By default (`includeOpsAsSudoAdmins: true`), server OPs and the console/RCON are Sudo Admins, and `userAccess.mode` is `ALL`.
3. As a player, run `/sudo time set day`.
4. As an admin, click `[Approve]` / `[Reject]`, click the command preview to inspect, or run `/pseudo approve` / `/pseudo reject [reason]`.
5. Configure restrictions live with [[Commands]] or edit `config/pseudo.json` (see [[Configuration]]).
