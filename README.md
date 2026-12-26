# Chunk Claim

Simple, fast, and safe `16x16` chunk land protection plugin for Minecraft Survival (SMP) servers running on **Calcite**, written in **Calx**.

## Features (v0.1.0)

- Claim and release chunks (`/claim`, `/unclaim`) with configurable per-player quota (default: `9`).
- Global per-player trust list (`/trust <player>`, `/untrust <player>`) with offline `/untrust` support and tab-completion.
- Privacy-aware `/claim info` (shows trusted list only to the owner and admins; trusted players see their own access; outsiders see only the owner) and `/claim list`.
- Administrative unclaim and interaction bypass (`/claim admin unclaim`, `chunkclaim.admin`).
- Full isolation across Overworld, Nether, and The End with exact negative-coordinate chunk math (`>> 4`, aligned with `F3 + G`).
- Protection against:
  - Block breaking and block placing (with 1-second action-bar deny cooldown).
  - Containers, redstone switches, doors, trapdoors, beds, shulker boxes, armor stands, and bucket/fire-starter border placement.
  - Explosions (TNT, Creepers, Ghasts, beds — strips only protected blocks).
  - Cross-border pistons (pushing into or pulling out of foreign claims).
  - Cross-border fluid flow (water and lava stop at chunk borders, preventing external lavacasts).
  - Damage and interaction with passive mobs, villagers, item frames, paintings, and storage minecarts/boats (hostile mobs remain attackable).
- Crash-safe persistence surviving server restarts.

## Installation (Calcite 1.0.0 / Minecraft 26.4.1)

1. Copy `chunkclaim.wasm` (cross-platform: Windows, Linux, macOS) **or** the native library (`chunkclaim.dll` / `libchunkclaim.so` / `libchunkclaim.dylib`) into your server's `plugins/` folder.
2. Copy `plugin.toml` beside it as `plugins/chunkclaim.toml`.
3. Start the server.

## Configuration

Calcite generates `plugins/chunkclaim/config.toml` automatically:

```toml
max_chunks_per_player = 9
```

## Commands & Permissions

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/claim` | Claims your current chunk (validates availability and quota) | `chunkclaim.use` |
| `/unclaim` | Releases your current chunk (owner only) | `chunkclaim.use` |
| `/trust <player>` | Authorizes an online player across all of your claimed chunks | `chunkclaim.use` |
| `/untrust <player>` | Revokes a player's authorization (works offline too) | `chunkclaim.use` |
| `/claim info` | Shows current chunk coordinates, owner, and trust status | `chunkclaim.use` |
| `/claim list` | Lists your claimed chunks and remaining quota (e.g. `3/9`) | `chunkclaim.use` |
| `/claim admin unclaim` | Administratively removes protection from the current chunk | `chunkclaim.admin` |

## Building from Source

```bash
# Cross-platform WebAssembly release build (recommended for distribution)
calx build --target wasm32 --release src/plugin.calx -o build/chunkclaim.wasm

# Native release build for the current OS
calx build --plugin --release src/plugin.calx -o build/chunkclaim.dll
```

## Running Tests

```bash
calx test tests/coords_test.calx
calx test tests/store_test.calx
calx test tests/persistence_test.calx
calx test tests/commands_test.calx
calx test tests/events_test.calx
calx test tests/lifecycle_test.calx
```

## License

MIT — see [LICENSE](./LICENSE).
