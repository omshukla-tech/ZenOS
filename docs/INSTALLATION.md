# Install ZenOS

## Download

Get the ZenOS 2.0 ISO from the [GitHub Releases page](https://github.com/omshukla-tech/ZenOS/releases/tag/v2.0).

The current ISO is hosted on Google Drive because GitHub Releases rejects individual files larger than 2 GiB. The release page links to the external download. Make sure you are downloading the file named `zenos.iso`.

## Before installing

- Back up important files from the target computer.
- Use a USB drive with at least 8 GB capacity. Creating the installer erases the USB drive.
- Keep the computer connected to power during installation.
- ZenOS is an Ubuntu-based live distribution using the Cinnamon desktop. Hardware compatibility depends on the computer and its firmware.

## Create a bootable USB

### Windows

1. Download and install [Rufus](https://rufus.ie/).
2. Connect the USB drive.
3. Select the ZenOS ISO in Rufus.
4. Choose the partition scheme appropriate for the target computer (GPT for most modern UEFI systems).
5. Start writing and wait for completion.

### macOS or Linux

Use [balenaEtcher](https://etcher.balena.io/):

1. Select the ZenOS ISO.
2. Select the USB drive.
3. Choose **Flash** and wait for verification to finish.

## Boot the live system

1. Safely eject the USB drive.
2. Connect it to the target computer.
3. Open the computer's boot menu (the key varies by manufacturer; common keys include F12, F9, Esc or F8).
4. Select the USB device.
5. Try the live environment first, if offered, and check Wi-Fi, display, keyboard, touchpad and sound.

## Install

Follow the installer shown in the live environment, if available. Read every disk/partition prompt carefully. Selecting or formatting the wrong disk can erase its data. Back up first.

If the ISO boots but the installer is unavailable or fails, report the computer model and the exact error in a GitHub issue rather than guessing at a partition layout.

## Verify the ISO checksum

The project maintainer should publish a SHA-256 checksum alongside each release. After downloading, compare the locally calculated value with the checksum published by the maintainer.

On macOS:

```bash
shasum -a 256 ~/Downloads/zenos.iso
```

On Linux:

```bash
sha256sum ~/Downloads/zenos.iso
```

A checksum only confirms that the downloaded file matches the published checksum; it does not independently prove who built the ISO.

## Support

For bugs or installation problems, open an issue at:
https://github.com/omshukla-tech/ZenOS/issues
