<div align="center">

# Trin Civil Pack V3 — The Trims Of Freedom

Immersive Vehicles (MTS/IV) content pack adding 34+ vehicle models with 10+ skins each—drivable, functional, and customizable.

![Trin Banner](https://raw.githubusercontent.com/TheOddlySeagull/Trin-Civil-Pack-V3/master/.github/banner.png)

[![Discord](https://img.shields.io/badge/Discord-join-7289DA?logo=discord&logoColor=white)](https://discord.gg/ujQR3wf)
[![Build Status](https://github.com/TheOddlySeagull/Trin-Civil-Pack-V3/actions/workflows/build.yml/badge.svg)](https://github.com/TheOddlySeagull/Trin-Civil-Pack-V3/actions/workflows/build.yml)

</div>

## Overview

Trin is a fictional brand for the Immersive Vehicles mod. This pack brings a wide range of cars, utility vehicles, trucks, and more to Minecraft. It is compatible with Trin & UNU parts. This is the V3/V4 generation of the pack.

Note: This pack does not add parts. You need the Trin Part Pack for engines, wheels, seats, etc. Without it, vehicles will not spawn.

- Trin Part Pack (required): https://www.curseforge.com/minecraft/mc-mods/trin-part-pack

## Download

- GitHub Actions Artifacts: Each build uploads ready-to-use JARs for 1.12.2, 1.16.5, and 1.20.1 under the Actions run artifacts.
- Releases: Push a numeric version tag (for example, `4.5.1`) to trigger a release with attached JARs. The tag is the release version source of truth.

## Requirements

- Minecraft with Immersive Vehicles (MTS/IV)
- Trin Part Pack (required for parts)
- Build targets: 1.12.2, 1.16.5, and 1.20.1. Supported Minecraft versions and mod loaders are recorded in `utils/release_compatibility.json`.

## Installation (Players)

1. Install Immersive Vehicles (MTS/IV) in your Minecraft mod setup.
2. Download the Trin Part Pack and this pack’s JAR.
3. Place both JARs into your `mods` folder.
4. Launch the game.

## Building (Developers)

The Gradle multi-module build uses [Trin-Pack-Utils](https://github.com/TheOddlySeagull/Trin-Pack-Utils) as a pinned Git submodule.

Prerequisites:
- JDK 8 for Minecraft 1.12.2 and 1.16.5; JDK 17 for Minecraft 1.20.1.
- Python 3.10+ and Git (Gradle wrapper included).

From the repository root, initialise the submodule and install its dependencies:

```sh
git submodule update --init --recursive
python -m pip install -r utils/requirements.txt
```

Build all three targets (replace the JDK paths with your installations):

```sh
python utils/compile.py --java8-home "/path/to/jdk8" --java17-home "/path/to/jdk17"
```

Build one target:

```sh
python utils/compile.py --versions 1.20.1 --java17-home "/path/to/jdk17"
```

The same commands work on Windows with the appropriate JDK paths. The shared compiler selects the platform's Gradle wrapper. Artifacts appear under `out/` as `Trin Civil Pack-<mcversion>-<packversion>.jar`.

The pack-specific settings are in `pack-utils.json`. ID conversion runs for every configured target; item model generation and texture relocation run only for 1.20.1. Specular maps are generated before building, as in the previous CI workflow, with tolerance 0, without overwriting existing maps or deleting orphaned maps. JSON validation is not enabled as a build requirement. The compiler restores material IDs, item textures and generated item models after builds, including ordinary build failures. Do not edit the assets during compilation.

For manual damage-animation maintenance, the former `model_damaged.py` is replaced by the shared command:

```sh
python utils/vehicle_damager.py mccore/src/main/resources/assets/iv_tcp_v3_civil/jsondefs/vehicles
```

CI:
- GitHub Actions checks out the pinned submodule, builds on push/PR, uploads artifacts for all three targets, and publishes releases on numeric version tags.
- Release notes and the attached `release-compatibility.json` describe the supported versions per existing JAR. Publishing to CurseForge and Modrinth remains manual.
- Tagged builds embed the tag version in all Forge and NeoForge metadata. Other builds use `global_version`, unless `--release-version <version>` is supplied to the shared compiler.
- To update the shared tools, select a new commit inside `utils` and commit the changed submodule pointer in this repository.

## Other Trin Packs

- Trin Emergency Pack: https://www.curseforge.com/minecraft/mc-mods/immersive-vehicles-trin-emergency-pack
- Trin Civil Pack V2: https://www.curseforge.com/minecraft/mc-mods/immersive-vehicles-trin-civil-pack-v2
- Trin Decor Pack: https://www.curseforge.com/minecraft/mc-mods/immersive-vehicles-trin-decor-pack

## Online Configurator

Configure and visualize your dream Trin model with the Trin online configurator:  
https://trin.legends-of-gramdatis.com

## Feedback & Community

- Discord (official): https://discord.gg/ujQR3wf
- Issues: Use this repo’s Issues to report bugs or request features.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for version history and changes.

## License & Credits

- Content and branding are © TheOddlySeagull and contributors. All rights reserved unless otherwise stated.
- Immersive Vehicles by its respective authors.
- Thanks to contributors like cowboycosmic for physics and tweaks.
