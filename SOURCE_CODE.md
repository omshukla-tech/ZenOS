# ZenOS source layout

ZenOS is a reproducible, Ubuntu-based live Linux distribution with custom ZenOS branding and a Cinnamon desktop. It is not a separately written kernel or a from-scratch Linux operating system.

## What this repository contains

- `linuxlive.yaml`: authoritative ZenOS build specification (Ubuntu base, Cinnamon desktop, Firefox, version 2.0, Asia/Kolkata, automatic login and branding references).
- `assets/logo.png` and `assets/wallpaper.png`: ZenOS visual assets consumed by the build.
- `.github/workflows/build.yml`: CI entry point. It calls the LinuxLive reusable build workflow pinned to `v0.9.6`, keeps the ISO artifact for 30 days, and uses read-only repository contents permission.
- `vendor/linuxlive`: pinned LinuxLive build-engine source, included as a Git submodule at commit `a95ddec65aa336841a9f4b94996daec8d8089ac5`.
- `docs/INSTALLATION.md`: end-user USB creation, installation precautions and checksum instructions.

## Upstream components and source

- LinuxLive build engine: https://github.com/Eric-Ness/linuxlive
- LinuxLive distro template: https://github.com/Eric-Ness/linuxlive-distro
- Ubuntu base packages, Cinnamon, Firefox, Linux kernel and dependencies are installed from their upstream Ubuntu repositories during the build. Their complete upstream source trees are not copied into this repository; use the corresponding Ubuntu source packages and upstream project repositories for those components.

## Reproducible build

The successful GitHub Actions run used:
- Run: https://github.com/omshukla-tech/ZenOS/actions/runs/47690713702
- Branch: `main`
- Commit: `ba682366c46184d728ce4cde2d3e5a89ba52136b`
- Reusable workflow: `Eric-Ness/linuxlive/.github/workflows/build.yml@v0.9.6`
- Checks: specification validation, image build, ISO assembly/inspection, boot tests, persistence test, installation test and verification.

To clone the repository and its pinned build engine:

```bash
git clone --recurse-submodules https://github.com/omshukla-tech/ZenOS.git
cd ZenOS
```

If already cloned:

```bash
git submodule update --init --recursive
```

The official build path is GitHub Actions. Push a build-related change to `main`, or open Actions → build → Run workflow. The `iso-zenos` artifact is retained for 30 days. The published ZenOS 2.0 ISO is linked from the [GitHub Release](https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0); it is hosted externally because the ISO exceeds GitHub Releases' per-file upload limit.

For local builds, follow the [LinuxLive local build documentation](https://docs.linuxlive.com/spec/building-locally/) and use this repository's `linuxlive.yaml`.

## Important distinction

The ISO artifact is a compiled operating-system image, not source code. This repository stores ZenOS's own configuration and branding plus a pinned copy of its build engine. Ubuntu, Cinnamon, Firefox, the kernel, firmware and other packaged components remain upstream dependencies and are fetched at build time. This documents the actual source boundary without claiming that all upstream Linux source code was authored by ZenOS.
