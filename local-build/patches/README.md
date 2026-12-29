# Patches for Loop

`loop-build.sh` applies these before each Loop build:

- `*.patch` here applies to LoopWorkspace itself.
- `<Submodule>/*.patch` applies inside that submodule, for example `LoopKit/` or `Loop/`.

Patches for the other apps go in `../patches-<app>/` (for example `patches-follow/`).
Commit and push a patch to the fork; the next `auto` run picks it up and rebuilds.
This file is ignored: only `*.patch` files are applied.
