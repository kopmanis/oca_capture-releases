# OCA Capture — downloads

**OCA Capture** (Orange Can Astronomy) records planetary video from INDI cameras. It runs on your Mac
or Linux computer and drives a small computer at the telescope (a Raspberry Pi running INDI, or
StellarMate) over the network: you draw the region of interest on a live preview, set exposure and
gain, and press Record. The scope computer writes the SER file to its own drive, so a Wi-Fi dropout
never stops a recording. Through INDI it also moves the mount and focuser to keep the planet centred
and in focus, and copies finished recordings back to your computer.

This repository only hosts the downloads. **[Get the latest release →](../../releases/latest)**

## Which file?

| Your computer | Download | Then |
|---|---|---|
| Mac with Apple silicon (M1 or later), macOS 11 or later | `oca-capture-<version>-macos-arm64.zip` | Unzip and drag **OCA Capture.app** to Applications |
| Linux (64-bit Intel/AMD) | `oca-capture-<version>-linux-x86_64.tar.gz` | `tar xzf` the file and run `./oca_capture` |

There is no Windows version: copying recordings from the scope computer relies on `rsync`, which
Windows doesn't have. Intel Macs and macOS 10.15 or earlier are not supported.

Each download also contains the full specification, `OCA Capture — Spec.md`, which explains the
hardware setup, setting up the scope computer, and every part of the app.

Ignore the **Source code (zip / tar.gz)** links GitHub adds to every release: in this repository
they only contain this page.

## What you need at the telescope

- An INDI camera (developed with a ZWO ASI183MC), and optionally an INDI mount and focuser.
- A small Linux computer running INDI: a Raspberry Pi 4 (a Pi 5 is better) with free Raspberry Pi
  OS, or StellarMate. OCA Capture can write a ready-to-boot SD card for a new Pi itself (server menu
  → **Set up a new scope Pi…**).
- An SSD on that computer for recordings, and SSH key login from your Mac (the spec explains both).

## First launch on macOS

The app isn't code-signed yet, so macOS warns about it the first time. If it "can't be opened" or
"can't be verified", open **System Settings → Privacy & Security**, scroll down and click **Open
Anyway** next to OCA Capture, then confirm. (On older macOS, right-click the app and choose
**Open**.)

macOS also asks once whether OCA Capture may find devices on your local network. Allow it: that's
how it finds and connects to the scope computer.

## Problems or suggestions

Open an issue on the **[Issues](../../issues)** page of this repository. Say which version and
operating system you used, your camera and scope computer, what you did, and what happened;
screenshots help.
