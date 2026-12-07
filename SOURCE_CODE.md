# ZenOS — Source Code

This repository contains the ZenOS distribution configuration, project branding, build workflow and supporting source files.

## Project files

| Area | Purpose |
| --- | --- |
| [Distribution specification](linuxlive.yaml) | Defines the ZenOS 2.0 system and desktop setup |
| [Project logo](assets/logo.png) | ZenOS visual identity |
| [Desktop wallpaper](assets/wallpaper.png) | Background used by the distribution |
| [Desktop preview](assets/desktop-preview.webp) | Full-screen screenshot of ZenOS |
| `.github/workflows/` | Automated ISO build workflow |
| `docs/` | Installation documentation |
| `vendor/` | Included supporting source and its notices |

## Build

Clone the repository:

```bash
git clone https://github.com/omshukla-tech/ZenOS.git
cd ZenOS
```

The GitHub Actions workflow is available from the repository's [Actions page](https://github.com/omshukla-tech/ZenOS/actions). It currently calls a pinned upstream reusable build workflow. The corresponding supporting source snapshot is also included under `vendor/` for inspection and local development; the CI workflow has not yet been changed to execute that local copy.

## Third-party components and licensing

ZenOS is based on Ubuntu and uses the Cinnamon desktop. The Linux kernel, base-system packages, desktop components, firmware and other upstream software retain their respective copyrights and licenses.

The supporting build source included under `vendor/` retains its original license and copyright notices in the same directory. Do not remove or replace those notices when redistributing or modifying the included source.

The top-level [`LICENSE`](LICENSE) applies according to its own terms. Third-party components remain subject to their individual licenses.

## Scope

ZenOS is a custom Linux distribution built on an existing Linux foundation. This repository contains the ZenOS-specific configuration and branding, build automation and included supporting source. It is not a separately written kernel or an operating system built from scratch.
