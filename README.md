# ZenOS

**A Linux desktop with its own identity. Built on Ubuntu, shaped as ZenOS.**

ZenOS is a custom-branded Ubuntu-based live Linux distribution using the Cinnamon desktop. This repository contains the ZenOS build specification, visual assets, and reproducible GitHub Actions build workflow.

<details>
<summary>Project overview</summary>

| Component | Configuration |
|---|---|
| Release | [ZenOS 2.0](https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0) |
| Base | Ubuntu |
| Desktop | Cinnamon |
| Branding | ZenOS logo, wallpaper and orange accent |
| Build engine | [LinuxLive](https://github.com/Eric-Ness/linuxlive) |

</details>

## Download ZenOS

**[Get ZenOS 2.0](https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0)**

The current ISO is hosted on Google Drive because GitHub Releases limits individual uploaded assets to 2 GiB. Open the release page and use its **Download ZenOS 2.0 ISO** link.

## Install

Read the [ZenOS installation guide](docs/INSTALLATION.md) for instructions to create a bootable USB, boot the live system, install safely, and calculate the ISO's SHA-256 checksum.

## Build from source

The official build runs through GitHub Actions:

1. Open the [Actions build workflow](https://github.com/omshukla-tech/ZenOS/actions/workflows/build.yml).
2. Select **Run workflow** to start a build manually, or push a build-related change to `main`.
3. Open the completed run and download the `iso-zenos` artifact.

The workflow validates the spec, builds the image and ISO, and runs LinuxLive's automated checks.

### Local checkout

Clone this repository with its pinned build-engine submodule:

```bash
git clone --recurse-submodules https://github.com/omshukla-tech/ZenOS.git
cd ZenOS
```

The authoritative distro configuration is `linuxlive.yaml`. For local build instructions, see the [LinuxLive documentation](https://docs.linuxlive.com/spec/building-locally/).

## Repository layout

```text
ZenOS/
├── .github/workflows/build.yml  # Automated ISO build
├── assets/
│   ├── logo.png
│   └── wallpaper.png
├── docs/
│   └── INSTALLATION.md          # USB, installation and verification guide
├── vendor/linuxlive             # Pinned build-engine submodule
├── linuxlive.yaml               # ZenOS distribution specification
├── SOURCE_CODE.md               # Source scope and upstream components
└── README.md
```

## Source and attribution

ZenOS is currently a custom Ubuntu-based distribution assembled with the LinuxLive build engine. It is not a separately written Linux kernel or an operating system built entirely from scratch. Ubuntu packages, the Linux kernel, Cinnamon and other upstream components retain their own source code, copyrights and licenses.

See [SOURCE_CODE.md](SOURCE_CODE.md) for the source boundaries, pinned build engine and reproducible build details.

## Contributing and support

Bug reports and installation feedback are welcome through [GitHub Issues](https://github.com/omshukla-tech/ZenOS/issues).

