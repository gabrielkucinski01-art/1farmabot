# FarmBot — Fabric 1.21.11

This repository contains the updated FarmBot source and a GitHub Actions workflow that builds an installable Fabric mod JAR.

## Build on GitHub
1. Upload the **contents** of this folder to the root of your GitHub repository (not an extra nested `farmbot` folder).
2. Keep `.github/workflows/build.yml` in place.
3. Open the **Actions** tab and run **Build FarmBot (Fabric 1.21.11)**, or push a commit to `main`.
4. When the run succeeds, download the `FarmBot-Fabric-1.21.11` artifact from the run summary.

## Requirements
- Minecraft 1.21.11
- Fabric Loader 0.18.1 or newer
- Fabric API for Minecraft 1.21.11
- Java 21

## In-game commands
- `/set 1` ... `/set 4` — mark field corners (at least two points).
- `/farmbot chest` — while looking at a chest or barrel, set the storage location.
- `/farmbot start`, `/farmbot stop`, `/farmbot status`
- `/plug` — harvest only.
- `/seed` — plant only.
- Press `V` to open the statistics screen.

Note: the source ZIP describes itself as a Minecraft 1.21.11 mod. This build is therefore configured for 1.21.11, not 1.21.4.
