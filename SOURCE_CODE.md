# ZenOS — Source Code

ZenOS is an Ubuntu-based Linux distribution with the Cinnamon desktop and ZenOS branding. This document describes the source files included in this repository and how the project is built.

## Project source

| Path | Purpose |
| --- | --- |
| `linuxlive.yaml` | ZenOS 2.0 system and desktop configuration |
| `assets/logo.png` | ZenOS logo |
| `assets/wallpaper.png` | ZenOS desktop wallpaper |
| `.github/workflows/build.yml` | Automated ISO build workflow |
| `docs/INSTALLATION.md` | Installation instructions |
| `vendor/linuxlive/` | Included LinuxLive build-engine source snapshot |

## Included build-engine source

The complete LinuxLive v0.9.6 source snapshot is stored directly in `vendor/linuxlive/`. It includes the Python package, build and ISO assembly scripts, tests, examples, and upstream documentation.

- Version: `v0.9.6`
- Resolved commit: `631e8763f3e808708a89b1aa96e782dcd07a5552`
- License: `GPL-3.0-or-later`

The original license and copyright notices are preserved in `vendor/linuxlive/LICENSE`. LinuxLive is third-party code included as part of the ZenOS build source; it is not represented as code originally authored by ZenOS.

## Build

The ZenOS configuration is defined in `linuxlive.yaml`. The GitHub Actions entry point is `.github/workflows/build.yml`.

**Current CI behaviour:** the workflow calls the LinuxLive reusable GitHub Actions workflow pinned to `v0.9.6`. The matching LinuxLive source snapshot is also included in `vendor/linuxlive/` for source access and local development. The current CI workflow has not yet been changed to execute the vendored copy.

To get the project source:

```bash
git clone https://github.com/omshukla-tech/ZenOS.git
cd ZenOS
```

## System components and licensing

ZenOS uses Ubuntu as its base, Cinnamon as its desktop environment, and Firefox as an included application. The Linux kernel, Ubuntu packages, Cinnamon, Firefox, firmware, and other upstream components are obtained from their respective distribution repositories and projects during image creation; their complete source trees are not bundled in this repository.

Each third-party component remains subject to its own license and copyright. The top-level `LICENSE` applies to the files it covers; the LinuxLive source retains its separate GPL-3.0-or-later license.

## Scope

The ISO is the built, bootable image. This repository contains the ZenOS configuration and branding, the included LinuxLive build-engine source snapshot, and the build automation. ZenOS is a custom Linux distribution based on Ubuntu, not a separately written kernel or an operating system built from scratch.
