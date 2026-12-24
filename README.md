<div align="center">

<img src="public/logo.png" width="128" alt="OpenDisplay app icon" />

# OpenDisplay Hyprland

**Use an iPhone or iPad as a low-latency extra display on Hyprland and other Linux Wayland desktops.**

[Install the iOS/iPadOS receiver](https://peetzweg.github.io/opendisplay/) · [Linux guide](Linux/README.md) · [Upstream project](https://github.com/peetzweg/opendisplay)

</div>

> [!WARNING]
> This is an experimental personal project. Compatibility may break without
> notice and maintenance is limited. Use it only if you are comfortable
> diagnosing Linux, Wayland, PipeWire, portal, and hardware-encoding issues.

## Current scope

OpenDisplay Hyprland is a Linux sender for the unmodified OpenDisplay iOS/iPadOS
receiver and wire protocol. It supports:

- **Hyprland** through `xdg-desktop-portal-hyprland` and headless outputs
  (the main tested setup, including Omarchy), and **KDE Plasma Wayland**
  through `xdg-desktop-portal-kde` and KScreen.
- **USB** through `usbmuxd` and **Wi-Fi** discovery through Avahi.
- **Extend** (the device becomes an extra monitor) and **Mirror** modes,
  switchable live without reconnecting.
- **Low latency**: PipeWire capture with in-process H.264 encoding. NVENC,
  VA-API (AMD/Intel) and x264 are supported; `auto` benchmarks them once and
  picks the fastest. Measured on an iPad over USB with 60 fps video: about
  14 ms typical and 18 ms worst-case delay at 58 fps.
- **A background service** (`opendisplayd`, a systemd user unit) that owns the
  session:
  - Closing the GUI or bar doesn't stop streaming.
  - Drops are retried and crashes resume.
  - The share dialog only appears the first time.
- **Clients**: `opendisplayctl` on the command line and a Qt Quick/Kirigami
  GUI. Both show status and live latency and control mode and settings. The
  service's JSON-lines control socket lets other front ends (bar widgets,
  scripts) drive it too.
- **Hyprland niceties**:
  - The virtual monitor keeps its mode across config reloads such as layout
    toggles and theme changes.
  - Frames are letterboxed, never stretched.
  - You choose which workspace appears on the device: automatic, a dedicated
    one, or a numbered one.

Other compositors and non-Wayland sessions are currently unsupported. Portal
behavior also depends on compositor and desktop versions, so successful setup
on one system does not guarantee identical behavior elsewhere.

## Quick start

```sh
# Arch: build and install the package (see the Linux guide), then:
systemctl --user enable --now opendisplayd.service

# Open the OpenDisplay app on the iPad/iPhone, then:
opendisplayctl extend      # or: mirror, toggle-mode, status, disconnect
```

The first connection shows the desktop's screen-share dialog; pick the
`OpenDisplay-…` monitor (or your laptop screen for mirror). Later connections
skip it. On Hyprland, add the one-line `hyprland.lua` hook from the
[Linux guide](Linux/README.md#run) so config reloads never reset the display.

## Receiver application

No modified mobile application is required. Install and run the same upstream
OpenDisplay receiver on an iPhone or iPad from the
[OpenDisplay installation page](https://peetzweg.github.io/opendisplay/).
The receiver currently requires iOS/iPadOS 16 or newer. The public
[TestFlight beta](https://testflight.apple.com/join/3NYaY11c) remains available
when offered by the upstream project.

## Linux installation and usage

An Arch Linux `PKGBUILD` is provided under
[`Linux/packaging/arch/`](Linux/packaging/arch/PKGBUILD). Source builds and the
package install `opendisplayd` (with its systemd user unit), `opendisplayctl`,
`opendisplay-gui`, and the standalone `opendisplay-linux` CLI.

For dependencies, package-building commands, the service and control
protocol, Wi-Fi and USB setup, monitor placement and scaling options,
KDE/Hyprland notes, and troubleshooting, use the dedicated
[Linux README](Linux/README.md).

## Contributing

All pull requests are welcome: bug fixes, new features, docs, and support for
other compositors or devices. Open them against `main`.

Before sending one, build it and run the tests from the repository root:

```sh
cmake -S Linux -B build/linux -DBUILD_TESTING=ON
cmake --build build/linux -j
ctest --test-dir build/linux --output-on-failure
```

If you tested on real hardware, mention your compositor, GPU and device.

## Credits and license

This project started from [tixwho/opendisplay-linux](https://github.com/tixwho/opendisplay-linux),
the original Linux port, and keeps its full commit history. It speaks the
protocol of [OpenDisplay](https://github.com/peetzweg/opendisplay) by
peetzweg, whose iOS/iPadOS receiver it uses unchanged. The macOS sender,
receiver, website, and Swift wire-protocol definitions live there.

Like both of them, this project is licensed under [GPL-3.0](LICENSE).
