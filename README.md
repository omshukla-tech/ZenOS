<!-- ZenOS project overview -->

<p align="center">
  <img src="assets/logo.png" alt="ZenOS logo" width="132">
</p>

<h1 align="center">ZenOS</h1>

<p align="center">
  <strong>A considered Linux experience, built on Ubuntu.</strong><br>
  A custom-branded desktop distribution with the Cinnamon desktop and a distinctive visual identity.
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
</p>

<p align="center">
  <a href="https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0"><strong>Download ZenOS 2.0</strong></a>
  &nbsp; · &nbsp;
  <a href="docs/INSTALLATION.md">Installation guide</a>
  &nbsp; · &nbsp;
  <a href="website/">Website files</a>
  &nbsp; · &nbsp;
  <a href="SOURCE_CODE.md">Source code</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/omshukla-tech/ZenOS/actions">Build history</a>
</p>

---

## About ZenOS

ZenOS is a custom Ubuntu-based live Linux distribution designed around the Cinnamon desktop. It brings together a familiar Linux foundation, a carefully defined desktop setup and a visual identity created for the project.

The project is developed as a reproducible distribution: its configuration, visual assets and build workflow are maintained in this repository.

## ZenOS 2.0

| Detail | Configuration |
| --- | --- |
| Release | **2.0** |
| Base system | Ubuntu |
| Desktop environment | Cinnamon |
| Session | Live desktop |
| Time zone | Asia/Kolkata |
| Login | Automatic login enabled |
| Brand accent | `#E0661F` |

The complete distribution configuration is maintained in the [distribution specification](linuxlive.yaml). Hardware compatibility may vary by computer and firmware.

## Desktop preview

<p align="center">
  <img src="assets/desktop-preview.webp" alt="Full-screen ZenOS 2.0 desktop showing its red sports-car background, Cinnamon bottom panel, application launchers, system tray and clock" width="100%">
</p>

<p align="center">
  <sub>ZenOS 2.0 — full desktop screenshot</sub>
</p>

The preview shows the complete desktop in use: the ZenOS menu, bottom panel, application launchers and system indicators. The desktop background and project branding are included separately in the repository's visual assets.

## Download ZenOS

### ZenOS 2.0 ISO

<p align="center">
  <a href="https://drive.google.com/uc?export=download&id=1UT5jkxoajGvUqRLpqVBGKl3YoQ2gQ-pC">
    <strong>Download ZenOS 2.0</strong>
  </a>
</p>

- [View the ZenOS 2.0 release](https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0)
- [Download the ISO directly](https://drive.google.com/uc?export=download&id=1UT5jkxoajGvUqRLpqVBGKl3YoQ2gQ-pC)

The ISO is hosted on Google Drive and linked from the GitHub release.

## Installation

1. Download the ISO.
2. Prepare a USB drive with at least 8 GB of capacity. Creating the installer erases the USB drive.
3. On Windows, use [Rufus](https://rufus.ie/). On macOS or Linux, use [balenaEtcher](https://etcher.balena.io/).
4. Restart the computer and select the USB drive from its boot menu.
5. Try the live session first, where available, and check the hardware you need.
6. Back up important data and carefully review disk and partition prompts before installing.

Read the complete **[installation guide](docs/INSTALLATION.md)** before making changes to a computer's storage.

## Build and development

The ZenOS project files are maintained in this repository. To get a local copy:

```bash
git clone https://github.com/omshukla-tech/ZenOS.git
cd ZenOS
```

The automated build workflow is available under **[GitHub Actions](https://github.com/omshukla-tech/ZenOS/actions)**.

1. Open the [build workflow](https://github.com/omshukla-tech/ZenOS/actions/workflows/build.yml).
2. Select **Run workflow** to start a manual build.
3. Open the completed run and download the generated ISO artifact.

Configuration, branding assets, supporting source files and workflow definitions are kept in the repository. See [Source code](SOURCE_CODE.md) for the project layout and licensing notes.

## Project structure

```text
ZenOS/
├── .github/workflows/   # Automated build workflow
├── assets/              # Logo, wallpaper and desktop preview
├── docs/                # Installation documentation
├── vendor/              # Included supporting source and notices
├── build specification  # Distribution configuration
├── LICENSE
├── README.md
└── SOURCE_CODE.md
```

## Licensing

ZenOS combines project-specific configuration and visual assets with third-party components. Each component remains subject to its applicable license and copyright notices. Third-party license and attribution files are preserved alongside the corresponding source in the repository.

See [LICENSE](LICENSE) and [Source code](SOURCE_CODE.md) for details.

## Support

For bug reports, installation problems or suggestions, open a [GitHub issue](https://github.com/omshukla-tech/ZenOS/issues).

When reporting a problem, include the computer model, the steps you followed and the exact error message. Do not include passwords, access tokens or other secrets.

---

<p align="center">
  <strong>ZenOS</strong><br>
  <sub>Ubuntu foundation · Cinnamon desktop · ZenOS identity</sub>
</p>
