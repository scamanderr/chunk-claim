Simple, fast, and safe **16x16 chunk land protection** for Minecraft Survival (SMP) servers running on **Calcite** (written in **Calx**). No client-side installation required.

## Features

- **Chunk claiming & quota:** Claim and release chunks with `/claim` and `/unclaim` with a configurable per-player limit (default: `9`).
- **Global trust list:** Share all of your claims with friends using `/trust <player>` and revoke anytime with `/untrust <player>` (works even when the player is offline) with full tab-completion.
- **Particle border visualization:** Inspect chunk boundaries in-game with `/claim show` (and optional 5-second auto-display after `/claim`), color-coded by ownership (green = own, cyan = trusted, red = other, gray = wilderness).
- **Territory enter/leave notifications:** Lightweight action-bar notifications when stepping, teleporting, or respawning into or out of claimed chunks (silent when walking across your own multi-chunk base; configurable via `show_territory_notifications`).
- **Privacy-aware inspection:** `/claim info` shows the full trusted list only to the owner and admins; trusted players see their own access, and outsiders see only the owner.
- **Claim management:** List all your claimed chunks and remaining quota with `/claim list`, plus admin unclaim (`/claim admin unclaim`) and protection bypass.
- **All dimensions isolated:** Full Overworld, Nether, and The End support with exact negative-coordinate math (`>> 4`, aligned with `F3 + G`).
- **Crash-safe persistence:** Claims, quotas, display names, and trust lists are saved atomically and survive server restarts.

## Grief Protection

- Blocks unauthorized block breaking and placing (with a 1-second action-bar deny cooldown).
- Protects containers, redstone switches, doors, trapdoors, beds, shulker boxes, armor stands, and blocks bucket/fire-starter placement across chunk borders.
- Strips only protected blocks from explosions (TNT, Creepers, Ghasts, beds) while leaving wilderness destructible.
- Blocks cross-border pistons (pushing into or pulling out of foreign claims).
- Blocks cross-border water and lava flow (prevents external lavacasts).
- Protects passive mobs, villagers, item frames, paintings, and storage minecarts/boats while keeping hostile mobs attackable.

## Commands & Permissions

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/claim` | Claims your current chunk (validates availability and quota) | `chunkclaim.use` |
| `/unclaim` | Releases your current chunk (owner only) | `chunkclaim.use` |
| `/trust <player>` | Authorizes an online player across all of your claimed chunks | `chunkclaim.use` |
| `/untrust <player>` | Revokes a player's authorization (works offline too) | `chunkclaim.use` |
| `/claim info` | Shows current chunk coordinates, owner, and trust status | `chunkclaim.use` |
| `/claim list` | Lists your claimed chunks and remaining quota (e.g. `3/9`) | `chunkclaim.use` |
| `/claim show` | Displays color-coded particle borders around your current chunk for 5 seconds | `chunkclaim.use` |
| `/claim admin unclaim` | Administratively removes protection from the current chunk | `chunkclaim.admin` |

### Permission Nodes

- `chunkclaim.use` — Player commands (`/claim`, `/unclaim`, `/trust`, `/untrust`, `/claim info`, `/claim list`, `/claim show`).
- `chunkclaim.admin` — Administrative unclaim (`/claim admin unclaim`) and protection bypass (default: OP).

## Configuration

Calcite automatically generates `plugins/chunkclaim/config.toml`:

```toml
max_chunks_per_player = 9
show_territory_notifications = true
auto_show_borders_on_claim = true
```

## Installation

1. Install directly from the server console with `/plugin install chunkclaim`, or download `chunkclaim.calcite` (cross-platform bundle for Windows, Linux, and macOS).
2. If installing manually, place `chunkclaim.calcite` in your server's `plugins/` folder.
3. Start the server (compatible with **Calcite 1.0.0** / **Minecraft 26.4.1**).
