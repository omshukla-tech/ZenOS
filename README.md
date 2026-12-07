# ZenOS

A custom Ubuntu-based Linux distribution with Cinnamon desktop and ZenOS branding.

## ZenOS 2.0

Download: https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0

## System configuration

- Base: Ubuntu
- Desktop: Cinnamon
- Browser: Firefox
- Timezone: Asia/Kolkata
- Branding: ZenOS logo and wallpaper
- Build engine: LinuxLive v0.9.6

## Source code

- `linuxlive.yaml` — ZenOS build configuration
- `assets/` — ZenOS logo and wallpaper
- `vendor/linuxlive/` — included LinuxLive build-engine source
- `.github/workflows/build.yml` — automated ISO build workflow
- `docs/` — installation documentation
- `SOURCE_CODE.md` — source information and licensing

## Build

Clone the repository:

    git clone https://github.com/omshukla-tech/ZenOS.git
    cd ZenOS

The GitHub Actions workflow builds and validates the ISO.

Actions: https://github.com/omshukla-tech/ZenOS/actions

## Upstream components

ZenOS uses Ubuntu, Cinnamon, Firefox and the Linux kernel from their respective upstream projects. Their original copyrights and licenses remain applicable.

LinuxLive source and its original GPL license are included under `vendor/linuxlive/`.

