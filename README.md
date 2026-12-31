# Chunk Claim

Simple, fast, and safe `16x16` chunk land protection plugin for Minecraft Survival (SMP) servers running on **Calcite**, written in **Calx**.

## Features (v0.3.0)

- Claim and release chunks (`/claim`, `/unclaim`, `/unclaim all` with 15-second confirmation) with configurable per-player quota (default: `9`), dynamic permission tiers (`chunkclaim.limit.<n>`, `chunkclaim.unlimited`), and admin per-player overrides (`/claim admin setlimit <player> <limit|reset>`).
- Granular trust roles (`/trust <player> [access|container|build]`, `/untrust <player>`) and per-chunk trust overrides (`/claim trust <player> [role]`, `/claim untrust <player>`) with offline `/untrust` support and tab-completion.
- Per-chunk protection flags (`/claim flag <pvp|explosions|fire_spread|mob_griefing|public_interact> <on|off>`) with a configurable server allowlist (`allowed_flags`).
- Automatic expiration of inactive claims (`expire_after_days`, `expire_check_interval_minutes`, `chunkclaim.noexpire`) with periodic sweeps and console logging.
- Privacy-aware `/claim info` (shows trusted list with roles only to the owner and admins; trusted players see their effective role; outsiders see only the owner) and `/claim list`.
- Administrative unclaim, custom quota limits, and interaction bypass (`/claim admin unclaim`, `/claim admin setlimit`, `chunkclaim.admin`).
- Action-bar territory enter/leave notifications when crossing chunk borders (configurable via `show_territory_notifications`).
- Particle chunk border visualization (`/claim show` and optional 5-second auto-display after `/claim`) color-coded by ownership (green = own, cyan = trusted, red = other, gray = wilderness).
- Color-coded ASCII chunk minimap (`/claim map`) with cardinal compass (`N / E / S / W`), configurable grid radius (`map_radius = 3` for `7x7`, fits in default chat), and nearby owner legend.
- Automatic client localization (`en`, `pt`, `es`) based on each player's Minecraft client locale with configurable server fallback (`default_language = "en"`).
- Full isolation across Overworld, Nether, and The End with exact negative-coordinate chunk math (`>> 4`, aligned with `F3 + G`).
- Protection against:
  - Block breaking and block placing (with 1-second action-bar deny cooldown).
  - Containers, redstone switches, doors, trapdoors, beds, shulker boxes, armor stands, and bucket/fire-starter border placement.
  - Explosions (TNT, Creepers, Ghasts, beds — strips only protected blocks).
  - Cross-border pistons (pushing into or pulling out of foreign claims).
  - Cross-border fluid flow (water and lava stop at chunk borders, preventing external lavacasts).
  - Damage and interaction with passive mobs, villagers, item frames, paintings, and storage minecarts/boats (hostile mobs remain attackable).
- Crash-safe persistence surviving server restarts.

## Installation (Calcite 1.0.2 / Minecraft 26.4.1)

### Recommended: Cross-Platform Bundle (`.calcite`)

1. Download `chunkclaim.calcite` from the [Releases](https://github.com/scamanderr/chunk-claim/releases) page.
2. Drop `chunkclaim.calcite` into your server's `plugins/` folder (works on Windows, Linux, and macOS via sandboxed `plugin.wasm`, with optional native binaries included for `trusted-plugins`).
3. Start the server.

### Manual / Standalone Build

1. Copy `plugin.wasm` (renamed to `chunkclaim.wasm`) **or** the native library (`chunkclaim.dll` / `libchunkclaim.so` / `libchunkclaim.dylib`) into your server's `plugins/` folder.
2. Copy `plugin.toml` beside it as `plugins/chunkclaim.toml`.
3. Start the server.

## Configuration

Calcite generates `plugins/chunkclaim/config.toml` automatically:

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

## Commands & Permissions

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/claim` | Claims your current chunk (validates availability and quota) | `chunkclaim.use` |
| `/unclaim` | Releases your current chunk (owner only) | `chunkclaim.use` |
| `/unclaim all` | Releases all of your claimed chunks after a 15-second `/unclaim all confirm` step | `chunkclaim.use` |
| `/trust <player> [access\|container\|build]` | Authorizes an online player across all of your claimed chunks (default: `build`) | `chunkclaim.use` |
| `/untrust <player>` | Revokes a player's global authorization (works offline too) | `chunkclaim.use` |
| `/claim trust <player> [access\|container\|build]` | Sets a per-chunk trust role override in your current chunk | `chunkclaim.use` |
| `/claim untrust <player>` | Removes a per-chunk trust override in your current chunk | `chunkclaim.use` |
| `/claim flag [flag] [on\|off]` | Lists or toggles per-chunk flags (`pvp`, `explosions`, `fire_spread`, `mob_griefing`, `public_interact`) | `chunkclaim.use` |
| `/claim info` | Shows current chunk coordinates, owner, and trust status | `chunkclaim.use` |
| `/claim list` | Lists your claimed chunks and remaining quota (e.g. `3/9`) | `chunkclaim.use` |
| `/claim show` | Displays color-coded particle borders around your current chunk for 5 seconds | `chunkclaim.use` |
| `/claim map` | Renders a color-coded ASCII chunk minimap with compass and nearby owners | `chunkclaim.use` |
| `/claim admin unclaim` | Administratively removes protection from the current chunk | `chunkclaim.admin` |
| `/claim admin setlimit <player> <limit\|reset>` | Sets or resets a custom chunk quota for a player | `chunkclaim.admin` |

### Additional Permission Nodes

- `chunkclaim.noexpire` — Exempts a player's claims from automatic inactivity expiration (default: OP).
- `chunkclaim.unlimited` — Grants unlimited chunk claims (default: nobody).
- `chunkclaim.limit.<n>` — Grants a higher quota tier for any `<n>` listed in `quota_tiers` (e.g. `chunkclaim.limit.16`, `chunkclaim.limit.32`).

## Building from Source

```bash
# Cross-platform WebAssembly release build (recommended for distribution)
calx build --target wasm32 --release src/plugin.calx -o build/chunkclaim/plugin.wasm

# Optional native release build for the current OS
# Linux x64:   build/chunkclaim/native/linux-x64.so
# Windows x64: build/chunkclaim/native/windows-x64.dll
# macOS arm64: build/chunkclaim/native/macos-arm64.dylib
calx build --plugin --release src/plugin.calx -o build/chunkclaim/native/windows-x64.dll

# Stage plugin.toml and directory listing assets, then pack the cross-platform .calcite bundle
mkdir -p build/chunkclaim/assets
cp plugin.toml build/chunkclaim/plugin.toml
cp assets/description.md build/chunkclaim/assets/description.md
cp assets/translations.json build/chunkclaim/assets/translations.json
calcite --pack-plugin build/chunkclaim
```

## Running Tests

```bash
calx test tests/coords_test.calx
calx test tests/store_test.calx
calx test tests/persistence_test.calx
calx test tests/commands_test.calx
calx test tests/events_test.calx
calx test tests/borders_test.calx
calx test tests/map_test.calx
calx test tests/i18n_test.calx
calx test tests/lifecycle_test.calx
```

## License

MIT — see [LICENSE](./LICENSE).
