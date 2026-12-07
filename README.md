<!--
  ZenOS — project README
  Keep this page factual: ZenOS is an Ubuntu-based distribution assembled with LinuxLive.
-->

<p align="center">
  <img src="assets/logo.png" alt="ZenOS logo" width="132">
</p>

<h1 align="center">ZenOS</h1>

<p align="center">
  <strong>A considered Linux experience, built on Ubuntu.</strong><br>
  An Ubuntu-based live distribution with the Cinnamon desktop and its own visual identity.
</p>

<p align="center">
  <a href="https://github.com/omshukla-tech/ZenOS/actions/workflows/build.yml">
    <img src="https://github.com/omshukla-tech/ZenOS/actions/workflows/build.yml/badge.svg?branch=main" alt="ZenOS build status">
  </a>
  <a href="https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0">
    <img src="https://img.shields.io/badge/release-v2.0-E0661F?style=flat" alt="ZenOS 2.0 release">
  </a>
  <a href="https://github.com/omshukla-tech/ZenOS">
    <img src="https://img.shields.io/badge/platform-Linux-F2A365?style=flat" alt="Platform: Linux">
  </a>
  <a href="https://github.com/Eric-Ness/linuxlive">
    <img src="https://img.shields.io/badge/build%20engine-LinuxLive%20v0.9.6-64748b?style=flat" alt="LinuxLive v0.9.6">
  </a>
</p>

<p align="center">
  <a href="https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0"><strong>Download ZenOS 2.0</strong></a>
  &nbsp; · &nbsp;
  <a href="docs/INSTALLATION.md">Installation guide</a>
  &nbsp; · &nbsp;
  <a href="SOURCE_CODE.md">Source code details</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/omshukla-tech/ZenOS/actions">Builds</a>
</p>

---

## Overview

ZenOS is a custom-branded, Ubuntu-based live Linux distribution. It combines the Ubuntu base with the Cinnamon desktop, Firefox, and ZenOS visual assets.

The project focuses on packaging a familiar Linux foundation as a distinct, bootable desktop experience. The distribution is described by a versioned build specification, while GitHub Actions automates image creation and validation.

> **Project scope:** ZenOS is a Linux distribution built on Ubuntu. It is not a new kernel or an operating system written from scratch. Ubuntu, Cinnamon, Firefox, the Linux kernel and other upstream components retain their own development histories and licenses.

## ZenOS 2.0 at a glance

| Area | Current configuration |
| --- | --- |
| Release | **2.0** |
| Base system | Ubuntu |
| Desktop environment | Cinnamon |
| Included application | Firefox |
| Browser homepage | Google |
| Time zone | Asia/Kolkata |
| Login | Automatic login enabled |
| Dock entry | Firefox |
| Brand accent | `#E0661F` |
| ISO build engine | LinuxLive `v0.9.6` |

The configuration above is defined in [`linuxlive.yaml`](linuxlive.yaml). Package versions and hardware compatibility depend on the upstream repositories and the target computer.

## Desktop preview

<p align="center">
  <img src="assets/desktop-preview.webp" alt="Full ZenOS 2.0 Cinnamon desktop screenshot showing the red sports-car wallpaper, bottom panel, application launchers, system tray and clock" width="100%">
</p>

<p align="center">
  <sub>ZenOS 2.0 running on the Cinnamon desktop. This is a full-screen capture of the desktop—not a standalone wallpaper image.</sub>
</p>

The screenshot shows the complete desktop presentation: the ZenOS-branded menu at the left of the bottom panel, file manager and Firefox launchers, plus the system tray, volume control and clock on the right. The background is the wallpaper used to give the desktop its visual identity, while the panel keeps everyday application access and system indicators visible.

The repository keeps the original build wallpaper and logo in [`assets/`](assets/). The full desktop capture is stored separately as [`assets/desktop-preview.webp`](assets/desktop-preview.webp), so the screenshot does not replace or alter the wallpaper file referenced by the build specification.

## Download

### ZenOS 2.0

<p align="center">
  <a href="https://drive.google.com/uc?export=download&id=1UT5jkxoajGvUqRLpqVBGKl3YoQ2gQ-pC">
    <strong>Download ZenOS 2.0 ISO</strong>
  </a>
</p>

- [Open the ZenOS 2.0 release page](https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0)
- [Direct ISO download](https://drive.google.com/uc?export=download&id=1UT5jkxoajGvUqRLpqVBGKl3YoQ2gQ-pC)

The ISO is hosted on Google Drive and linked from the GitHub release. The release currently has no file attached as a GitHub release asset.

## Installation

1. Download the ISO from the release page.
2. Prepare a USB drive of at least 8 GB. **Creating the installer erases the USB drive.**
3. On Windows, write the ISO using [Rufus](https://rufus.ie/). On macOS or Linux, use [balenaEtcher](https://etcher.balena.io/).
4. Restart the computer and select the USB drive from its boot menu.
5. Try the live environment first, where available, and check the hardware you need.
6. Before installing, back up your files and carefully review every disk and partition prompt.

For the detailed walkthrough and checksum commands, read the **[ZenOS installation guide](docs/INSTALLATION.md)**.

## Build from source

The repository contains the ZenOS build specification, visual assets, build automation, and a vendored LinuxLive source snapshot.

### Clone the repository

```bash
git clone https://github.com/omshukla-tech/ZenOS.git
cd ZenOS
```

Unlike the previous submodule-based layout, the LinuxLive source snapshot is included directly at `vendor/linuxlive/`. No submodule initialization is needed to inspect those files.

### Build with GitHub Actions

The current official CI entry point is [`.github/workflows/build.yml`](.github/workflows/build.yml).

1. Open **[GitHub Actions → build](https://github.com/omshukla-tech/ZenOS/actions/workflows/build.yml)**.
2. Select **Run workflow** to start a manual build, or push a build-related change to `main`.
3. Open the completed run and download the `iso-zenos` artifact.

The workflow calls the upstream LinuxLive reusable workflow pinned to `v0.9.6`. The matching LinuxLive source snapshot is included in this repository for inspection and local development; the current CI workflow still checks out and runs the upstream reusable workflow.

### Local build references

- [LinuxLive source included in this repository](vendor/linuxlive/)
- [LinuxLive upstream repository](https://github.com/Eric-Ness/linuxlive)
- [LinuxLive local build documentation](https://docs.linuxlive.com/spec/building-locally/)

The vendored source snapshot is identified in [`vendor/linuxlive/UPSTREAM.md`](vendor/linuxlive/UPSTREAM.md). Consult the upstream documentation for host dependencies and supported local build steps.

## Repository structure

```text
ZenOS/
├── .github/
│   └── workflows/
│       └── build.yml          # GitHub Actions entry point
├── assets/
│   ├── logo.png               # ZenOS logo
│   ├── wallpaper.png          # Wallpaper used by the ISO build
│   └── desktop-preview.webp   # Full Cinnamon desktop screenshot
├── docs/
│   └── INSTALLATION.md        # USB and installation guide
├── vendor/
│   └── linuxlive/             # LinuxLive v0.9.6 source snapshot
│       ├── linuxlive/         # Build engine Python package
│       ├── scripts/           # ISO assembly and test scripts
│       ├── tests/             # Upstream test suite
│       ├── examples/          # Upstream example specifications
│       ├── LICENSE            # Original GPL license
│       └── UPSTREAM.md        # Version and attribution details
├── linuxlive.yaml             # ZenOS distribution specification
├── SOURCE_CODE.md             # Source boundaries and build details
└── README.md
```

## Source code and licensing

This repository distinguishes ZenOS-specific configuration and assets from third-party components.

| Component | Location / source | Notes |
| --- | --- | --- |
| ZenOS build specification | [`linuxlive.yaml`](linuxlive.yaml) | Defines the current distribution configuration |
| ZenOS visual assets | [`assets/`](assets/) | Logo, build wallpaper and full desktop screenshot |
| Build workflow | [`.github/workflows/build.yml`](.github/workflows/build.yml) | Calls the pinned LinuxLive reusable workflow |
| LinuxLive build engine | [`vendor/linuxlive/`](vendor/linuxlive/) | Upstream v0.9.6 source snapshot |
| Ubuntu, kernel, Cinnamon and Firefox | Their respective upstream projects and Ubuntu repositories | Not copied in full into this repository |

The LinuxLive source is distributed under **GPL-3.0-or-later**. Its original [license](vendor/linuxlive/LICENSE), copyright notices and upstream attribution are preserved. The upstream build engine is the work of its original contributors; it is not claimed as ZenOS-authored code.

The top-level [`LICENSE`](LICENSE) applies according to its own terms. Third-party components remain subject to their respective licenses. See [`SOURCE_CODE.md`](SOURCE_CODE.md) for a more detailed explanation of what is and is not included.

## Contributing and support

Feedback, bug reports and installation issues are welcome.

- **Bug reports:** [Open a GitHub issue](https://github.com/omshukla-tech/ZenOS/issues)
- **Build history:** [GitHub Actions](https://github.com/omshukla-tech/ZenOS/actions)
- **Release notes and downloads:** [ZenOS releases](https://github.com/omshukla-tech/ZenOS/releases)

When reporting an issue, include your computer model, what you were trying to do, and the exact error or relevant log. Do not include passwords, access tokens or other secrets.

---

<p align="center">
  <strong>ZenOS</strong><br>
  <sub>Ubuntu foundation · Cinnamon desktop · ZenOS identity</sub>
</p>
