Simple, fast, and safe **16x16 chunk land protection** for Minecraft Survival (SMP) servers running on **Calcite** (written in **Calx**). No client-side installation required.

## Features

- **Chunk claiming & dynamic quotas:** Claim and release chunks with `/claim`, `/unclaim`, and `/unclaim all` (with 15-second two-step confirmation), configurable per-player limit (default: `9`), permission tiers (`chunkclaim.limit.<n>`, `chunkclaim.unlimited`), and `/claim admin setlimit`.
- **Granular trust roles & per-chunk overrides:** Share your claims with `/trust <player> [access|container|build]` (doors/switches only, containers, or full build) and set single-chunk overrides with `/claim trust` / `/claim untrust` (offline `/untrust` + full tab-completion).
- **Per-chunk protection flags:** Toggle `pvp`, `explosions`, `fire_spread`, `mob_griefing`, and `public_interact` per chunk via `/claim flag <flag> <on|off>`, controlled by a server-configurable `allowed_flags` allowlist.
- **Automatic inactive claim expiration:** Optional periodic cleanup (`expire_after_days`, `expire_check_interval_minutes`) of abandoned claims from inactive players, skipping online players and `chunkclaim.noexpire` holders.
- **Particle border visualization:** Inspect chunk boundaries in-game with `/claim show` (and optional 5-second auto-display after `/claim`), color-coded by ownership (green = own, cyan = trusted, red = other, gray = wilderness).
- **ASCII chunk minimap:** View surrounding claims right in chat with `/claim map`, including a compact cardinal compass (`N / E / S / W`), configurable grid radius (`map_radius = 3`), and a color-coded legend of nearby owners.
- **Automatic client localization (i18n):** Translates all commands, alerts, and map labels automatically to each player's Minecraft client language (**English**, **Portuguese**, and **Spanish**) with configurable server fallback (`default_language = "en"`).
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
| `/unclaim all` | Releases all of your claimed chunks after a 15-second `/unclaim all confirm` step | `chunkclaim.use` |
| `/trust <player> [access\|container\|build]` | Authorizes an online player across all of your claimed chunks (default: `build`) | `chunkclaim.use` |
| `/untrust <player>` | Revokes a player's global authorization (works offline too) | `chunkclaim.use` |
| `/claim trust <player> [access\|container\|build]` | Sets a per-chunk trust role override in the current chunk | `chunkclaim.use` |
| `/claim untrust <player>` | Removes a per-chunk trust override in the current chunk | `chunkclaim.use` |
| `/claim flag [flag] [on\|off]` | Lists or toggles per-chunk protection flags (`pvp`, `explosions`, `fire_spread`, `mob_griefing`, `public_interact`) | `chunkclaim.use` |
| `/claim info` | Shows current chunk coordinates, owner, and trust status | `chunkclaim.use` |
| `/claim list` | Lists your claimed chunks and remaining quota (e.g. `3/9`) | `chunkclaim.use` |
| `/claim show` | Displays color-coded particle borders around your current chunk for 5 seconds | `chunkclaim.use` |
| `/claim map` | Renders a color-coded ASCII chunk minimap with compass and nearby owners | `chunkclaim.use` |
| `/claim admin unclaim` | Administratively removes protection from the current chunk | `chunkclaim.admin` |
| `/claim admin setlimit <player> <limit\|reset>` | Sets or resets a custom chunk quota for a player | `chunkclaim.admin` |

### Permission Nodes

- `chunkclaim.use` — Player commands (`/claim`, `/unclaim`, `/unclaim all`, `/trust`, `/untrust`, `/claim info`, `/claim list`, `/claim show`, `/claim map`, `/claim trust`, `/claim untrust`, `/claim flag`).
- `chunkclaim.admin` — Administrative unclaim, custom quotas (`/claim admin setlimit`), and protection bypass (default: OP).
- `chunkclaim.noexpire` — Exempts a player's claims from inactivity expiration (default: OP).
- `chunkclaim.unlimited` — Unlimited chunk claims (default: nobody).
- `chunkclaim.limit.<n>` — Permission-based quota tiers matching `quota_tiers` in `config.toml`.

## Configuration

Calcite automatically generates `plugins/chunkclaim/config.toml`:

```toml
max_chunks_per_player = 9
show_territory_notifications = true
auto_show_borders_on_claim = true
map_radius = 3
default_language = "en"
allowed_flags = ["pvp", "explosions", "fire_spread", "mob_griefing", "public_interact"]
expire_after_days = 0
expire_check_interval_minutes = 60
quota_tiers = [16, 32, 64]
```

## Installation

1. Install directly from the server console with `/plugin install chunkclaim`, or download `chunkclaim.calcite` (cross-platform bundle for Windows, Linux, and macOS).
2. If installing manually, place `chunkclaim.calcite` in your server's `plugins/` folder.
3. Start the server (compatible with **Calcite 1.0.2** / **Minecraft 26.4.1**).
