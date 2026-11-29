---
name: complementary-plugins
description: List and install plugins that complement system-recovery-mode: snap-it. Use on "what goes with this plugin", "related plugins".
---

# Complementary plugins

Plugins that split a job with `system-recovery-mode` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `snap-it` | `danielrosehill` | Manage BTRFS snapshots via snapper and btrfs from Claude Code — create, list, diff, rollback, and prune subvolume snapshots | https://github.com/danielrosehill/Claude-Snap-It-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install snap-it@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- snap-it takes the snapshot first, system-recovery-mode repairs the system if a change breaks it.
