# Chunk Claim

Simple, fast, and safe `16x16` chunk land protection plugin for Minecraft Survival (SMP) servers running on **Calcite**, written in **Calx**.

## Features (v0.1)

- Claim and release chunks (`/claim`, `/unclaim`).
- Global per-player trust list (`/trust`, `/untrust`).
- Chunk inspection and quota listing (`/claim info`, `/claim list`).
- Administrative unclaim and bypass (`/claim admin unclaim`, `chunkclaim.admin`).
- Full isolation across Overworld, Nether, and The End with accurate negative-coordinate chunk math (`>> 4`).
- Protection against block break/place, container & interactable block access, explosions, cross-border piston griefing, cross-border fluid flow (water/lava), and passive entity/item frame damage.
- Atomic disk persistence (`claims.tmp` -> `claims.dat`) surviving server restarts.

## Commands & Permissions

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/claim` | Claims your current chunk (validates availability and quota) | `chunkclaim.use` |
| `/unclaim` | Releases your current chunk (owner only) | `chunkclaim.use` |
| `/trust <player>` | Authorizes a player across all of your claimed chunks | `chunkclaim.use` |
| `/untrust <player>` | Revokes a player's authorization | `chunkclaim.use` |
| `/claim info` | Shows current chunk coordinates, owner, and trusted players | `chunkclaim.use` |
| `/claim list` | Lists your claimed chunks and remaining quota (e.g. `3/9`) | `chunkclaim.use` |
| `/claim admin unclaim` | Administratively removes protection from the current chunk | `chunkclaim.admin` |

## Running Tests

```bash
calx test tests/coords_test.calx
calx test tests/store_test.calx
calx test tests/persistence_test.calx
calx test tests/commands_test.calx
calx test tests/events_test.calx
calx test tests/lifecycle_test.calx
```
