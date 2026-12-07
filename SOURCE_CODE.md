# ZenOS Source Code

ZenOS is a custom Ubuntu-based live Linux distribution using Cinnamon desktop.

It is not a separately written Linux kernel or an operating system built from scratch.

## ZenOS configuration

- `linuxlive.yaml`: Ubuntu base, Cinnamon desktop, Firefox, version 2.0, timezone and branding configuration.
- `assets/logo.png`: ZenOS logo.
- `assets/wallpaper.png`: ZenOS wallpaper.
- `.github/workflows/build.yml`: GitHub Actions build workflow.
- `docs/INSTALLATION.md`: Installation documentation.

## Included LinuxLive source

The LinuxLive build-engine source is included directly in:

`vendor/linuxlive/`

Upstream repository:
https://github.com/Eric-Ness/linuxlive

Release: v0.9.6

Annotated tag object:
a95ddec65aa336841a9f4b94996daec8d8089ac5

Resolved source commit:
631e8763f3e808708a89b1aa96e782dcd07a5552

License: GPL-3.0-or-later

The original upstream LICENSE file is preserved. LinuxLive remains the work of its original contributors.

## Other upstream components

Ubuntu, Linux kernel, Cinnamon, Firefox, firmware and other system packages come from their respective upstream sources and repositories.

Their complete source trees are not included here. Their respective licenses and copyrights remain applicable.

## Build process

The GitHub Actions workflow currently calls the LinuxLive reusable workflow pinned to v0.9.6:

https://github.com/Eric-Ness/linuxlive

The included `vendor/linuxlive/` directory provides the corresponding source snapshot for inspection and local development.

Build workflow:
https://github.com/omshukla-tech/ZenOS/actions

## Important distinction

The ISO is the compiled operating-system image.

This repository contains ZenOS configuration and branding, the LinuxLive source snapshot, and build automation. It does not claim ownership of Ubuntu, Cinnamon, Firefox or the upstream Linux kernel.

