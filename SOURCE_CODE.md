# ZenOS source layout

ZenOS is currently a reproducible Ubuntu-based live Linux distribution, not a separately written kernel or a from-scratch Linux operating system.

## What is in this repository

- `linuxlive.yaml`: the authoritative ZenOS build specification (Ubuntu base, Cinnamon desktop, Firefox, version 2.0, Asia/Kolkata, autologin, Firefox dock entry and homepage).
- `assets/logo.png` and `assets/wallpaper.png`: ZenOS branding assets consumed by the build.
- `.github/workflows/build.yml`: CI entry point. It invokes the LinuxLive build workflow pinned to release `v0.9.6`.
- `vendor/linuxlive`: the pinned LinuxLive build-engine source, included as a Git submodule at the exact commit used by the successful Actions build.

## Upstream components and source

- LinuxLive build engine: https://github.com/Eric-Ness/linuxlive
- LinuxLive distro template: https://github.com/Eric-Ness/linuxlive-distro
- Ubuntu base packages, Cinnamon, Firefox, Linux kernel and their dependencies are installed from their upstream Ubuntu repositories during the build. Their complete upstream source trees are not copied into this repository; use the corresponding Ubuntu source packages and upstream project repositories for those components.

The successful GitHub Actions run used:
- Run: https://github.com/omshukla-tech/ZenOS/actions/runs/47690713702
- Branch: `main`
- Commit: `ba682366c46184d728ce4cde2d3e5a89ba52136b`
- Reusable workflow: `Eric-Ness/linuxlive/.github/workflows/build.yml@v0.9.6`
- Build checks: spec validation, image build, ISO assembly/inspection, boot tests, persistence test, install test and verification all completed successfully.

## Clone including the build engine

Use `--recurse-submodules` so the pinned builder source is checked out too:

```bash
git clone --recurse-submodules https://github.com/omshukla-tech/ZenOS.git
cd ZenOS
```

If you already cloned the repository:

```bash
git submodule update --init --recursive
```

## Build

The official build path is GitHub Actions. Push changes to `main`, or open Actions → build → Run workflow. The workflow produces the ISO as the `iso-zenos` artifact.

For a local build, follow the LinuxLive upstream build instructions and use this repository's `linuxlive.yaml` specification:
https://docs.linuxlive.com/spec/building-locally/

## Important distinction

The ISO artifact is a compiled operating-system image, not source code. This repository stores ZenOS's own configuration and branding plus a pinned copy of its build engine. Ubuntu, Cinnamon, Firefox, the kernel, firmware and other packaged components remain upstream dependencies and are fetched at build time. This keeps the project reproducible without falsely claiming that all upstream Linux source code was authored by ZenOS.
