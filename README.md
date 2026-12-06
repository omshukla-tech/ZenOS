# ZenOS

**A clean, Ubuntu-based Linux distribution built around simplicity and a focused desktop experience.**

ZenOS is a personal Linux distribution project. It brings together an Ubuntu base, the Cinnamon desktop, Firefox, and custom ZenOS branding in a reproducible live ISO.

## Project details

| Component | Configuration |
|---|---|
| Distribution | ZenOS |
| Version | 2.0 |
| Base system | Ubuntu |
| Desktop environment | Cinnamon |
| Default browser | Firefox |
| Time zone | Asia/Kolkata |
| Login | Automatic login enabled |
| Build system | LinuxLive |

## Repository structure

```text
ZenOS/
├── .github/
│   └── workflows/
│       └── build.yml
├── assets/
│   ├── logo.png
│   └── wallpaper.png
├── vendor/
│   └── linuxlive/       # Pinned LinuxLive build-engine submodule
├── .gitmodules
├── linuxlive.yaml      # ZenOS build specification
├── SOURCE_CODE.md      # Source layout and build documentation
└── README.md
```

## Build ZenOS

ZenOS is built automatically with GitHub Actions.

1. Open the **Actions** tab in this repository.
2. Select the **build** workflow.
3. Run the workflow manually, or push a change to the `main` branch.
4. When the workflow completes, open the successful run.
5. Download the `iso-zenos` artifact.

The workflow validates the distribution specification, builds the system image, assembles the ISO, and runs automated boot, persistence, and installation checks.

[View GitHub Actions builds](https://github.com/omshukla-tech/ZenOS/actions/workflows/build.yml)

## Build locally

The local build process uses the LinuxLive build engine. See [SOURCE_CODE.md](SOURCE_CODE.md) for the repository source layout and the upstream local-build documentation.

## Source and acknowledgements

ZenOS uses the [LinuxLive build engine](https://github.com/Eric-Ness/linuxlive) to assemble its live system image. The distribution is based on Ubuntu and includes upstream components such as the Linux kernel, Cinnamon, and Firefox.

ZenOS configuration and branding are maintained in this repository. Upstream components retain their respective licenses and copyrights.

## License

See [LICENSE](LICENSE) for the license applying to this repository's project content. Individual upstream components are distributed under their own licenses.
