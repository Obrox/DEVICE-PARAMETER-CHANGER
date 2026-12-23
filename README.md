# SSAID Changer

A simple Android root module by **OBROX** for rotating the SSAID of selected apps. You can let it run automatically or rotate manually when needed.

## Features

- Automatic rotation at a set interval.
- Manual **Rotate now** option.
- Add or remove apps from the target list.
- Choose whether to restart the Android framework after scheduled rotations.
- Check the module status and recent activity through the WebUI.

## Requirements

- Android device with root access.
- KernelSU, APatch or Magisk for module installation.
- The app you want to target must have been opened at least once.

The installer supports the three root managers listed above, but the current WebUI uses the KernelSU `ksu.exec` API. WebUI controls may therefore not work on APatch or Magisk.

## Download

Download the module ZIP from the [Releases page](https://github.com/Obrox/SSAID-CHANGER/releases).

`Defence.sh` is a separate optional download. It is not part of the module ZIP.

## Installation

1. Download the latest module ZIP.
2. Open your root manager and install the ZIP as a module.
3. Reboot if your root manager asks you to.
4. Open the module's WebUI if it is supported by your setup.

## Getting started

1. Open the app you want to add at least once.
2. Open SSAID Changer's WebUI.
3. Add the app to the target list.
4. Set your preferred rotation interval.
5. Save your settings.

The default target is `com.pubg.imobile`. You can change it in the target-app settings.

## Settings

| Option | Default | Description |
|---|---:|---|
| Scheduled rotation | On | Turns automatic rotation on or off. |
| Interval | 3600 seconds | Time between scheduled rotations (1 hour by default). |
| Auto soft reboot | On | Requests a framework restart after scheduled rotation. |
| Target apps | `com.pubg.imobile` | Apps included in rotation. |

## WebUI

The WebUI has four main sections:

- **Status** – check whether the daemon is running and view the last rotation.
- **Settings** – change the interval and automatic restart option.
- **Target apps** – add or remove apps.
- **Actions** – rotate now, start or stop the daemon, or request a soft reboot.

A manual rotation may need a framework restart or device reboot before Android and the app pick up the new value.

## Defence.sh

`Defence.sh` is an optional one-tap helper distributed separately from the module. It is intended to use the installed SSAID Changer module to rotate the configured ID and then request a framework restart.

Install SSAID Changer first. Only download the helper from the official [Releases page](https://github.com/Obrox/SSAID-CHANGER/releases), and review it before running it with root permission. Depending on the device, a framework restart attempt may fall back to a full reboot.

## Troubleshooting

**The app's ID does not seem to change**
- Make sure the package name is correct.
- Open the app at least once before adding it.
- Check the module log for errors.
- A restart may be needed before the app sees the new value.

**The daemon is not running**
- Make sure the module is enabled.
- Check that scheduled rotation is turned on.
- Try starting the daemon from the WebUI.

**The WebUI is not working**
- The current WebUI relies on the KernelSU API. It may not work with APatch or Magisk.

## Uninstall

Remove the module through your root manager and reboot if requested. Uninstalling the module does not restore earlier SSAID values.

## Note

Changing an app's SSAID can affect sign-in sessions, app data and device recognition. Use the module only on devices and apps you are authorised to manage. Back up important data before testing.

---

**OBROX** · [GitHub Repository](https://github.com/Obrox/SSAID-CHANGER) · [Releases](https://github.com/Obrox/SSAID-CHANGER/releases)
