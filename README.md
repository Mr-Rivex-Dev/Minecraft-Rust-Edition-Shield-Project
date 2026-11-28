# Minecraft Rust Edition — Offline Sandbox (Development Build)

An original, offline voxel sandbox project written in Rust using Macroquad. It does **not** require Minecraft Java or Mojang account authentication and does not bundle Minecraft assets/code.

## Included now
- 3D voxel terrain generated locally
- Grass, dirt, stone, sand, wood, leaves, water-color block, brick block
- First-person camera and WASD/mouse movement; jump and gravity
- Left-click block removal and right-click placement
- 9-slot hotbar and a simple inventory overlay
- Title screen, pause screen, local JSON world saving (F5), loading from menu
- Branding files: installer logo, block icon variants, startup GIF
- GitHub Actions workflow for Windows portable EXE
- GitHub Actions workflow for Android APK (Docker-based Macroquad build)

## Controls (desktop)
- `W A S D`: move
- Mouse: look around
- Space: jump
- Left mouse: remove block
- Right mouse: place selected block
- `1`–`9`: select hotbar slot
- `Tab`: inventory overlay
- `F5`: save world
- `Esc`: pause menu

## Run locally
Install Rust from the official Rust toolchain website, then in this project folder:

```bash
cargo run
```

Release build:

```bash
cargo build --release
```

Windows executable: `target/release/minecraft-rust-edition.exe`

## Build through GitHub Actions
1. Create a GitHub repository and upload all project files (including the hidden `.github` folder).
2. Open the repository's **Actions** tab.
3. Choose **Build Windows EXE** and run it. Download the artifact after the run succeeds.
4. For Android, choose **Build Android APK**. This workflow uses the Macroquad cargo-apk Docker build environment and publishes APK files as an artifact.

The Android pipeline is provided but has not been run or device-tested from this generated archive. Desktop code has also not been compiled in this environment; treat this as a development package and verify the CI result before distributing.

## Project identity / assets
- `assets/branding/installer-logo.png` — supplied Rust logo image
- `assets/branding/game-icon.jpg` — supplied grass/dirt icon
- `assets/branding/startup.gif` — supplied splash animation
- `assets/branding/icon-*.png` — icon-size exports

The splash GIF is embedded and displayed briefly at startup.

## Current scope / roadmap
This is a playable sandbox foundation, not a complete Minecraft/Horizon-equivalent game. Missing systems include chunk streaming, robust collision, crafting recipes, item drops, mobs, redstone-like logic, multiplayer, touch controls designed for phones, graphics settings, and proper platform-specific save locations. These can be added in future milestones. No original Minecraft Java source is converted or included.

## License
Project code is offered under MIT. Macroquad and other dependencies keep their own licenses. Branding images supplied by the user are included for this project only.
