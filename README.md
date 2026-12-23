# SSAID Changer

**Auto SSAID Changer** is an Android root module by **OBROX** that manages per-app Android SSAID values for selected applications. It supports scheduled and manual rotation, configurable target packages, and an optional framework restart after scheduled rotations.

> **Version:** v1.0  
> **Module ID:** `autodeviceid`  
> **Author:** OBROX

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements and compatibility](#requirements-and-compatibility)
- [Download](#download)
- [Installation](#installation)
- [First-time setup](#first-time-setup)
- [Configuration](#configuration)
- [WebUI guide](#webui-guide)
- [Optional Defence.sh utility](#optional-defencesh-utility)
- [How the module works](#how-the-module-works)
- [Project files](#project-files)
- [Logs and troubleshooting](#logs-and-troubleshooting)
- [Uninstallation](#uninstallation)
- [Important notes](#important-notes)

## Overview

Android maintains an app-scoped SSAID (Android ID) for applications. This module is designed to update the stored SSAID value for configured packages on a rooted device.

You can configure the target package list, enable or disable scheduled rotation, set the rotation interval, and request a framework restart when required. The module also provides manual controls through its WebUI where the manager exposes the required KernelSU WebUI API.

## Features

- Scheduled SSAID rotation through a background daemon.
- Manual **Rotate now** action.
- Configurable rotation interval.
- Multiple target package support.
- Enable/disable scheduled rotation.
- Optional automatic framework restart after scheduled rotations.
- WebUI status, settings and action controls (on supported KernelSU WebUI environments).
- Handles Android's binary or text SSAID settings format when the required conversion utilities are available.
- Writes operation state and diagnostic logs for troubleshooting.

## Requirements and compatibility

- An Android device with root access.
- A supported root manager capable of installing the module: KernelSU, APatch or Magisk.
- A target application that has been launched at least once on the current Android user, so its SSAID entry exists.
- For binary XML conversion, the required `abx2xml` and `xml2abx` utilities must be available on the device.

**WebUI compatibility:** The installer contains detection for KernelSU, APatch and Magisk. However, the current WebUI JavaScript specifically checks for the KernelSU `ksu.exec` API. Therefore, WebUI functionality is not guaranteed on APatch or Magisk. Core shell-script behaviour and WebUI availability are separate compatibility questions.

Root-manager versions, Android versions and vendor modifications can affect behaviour. Test on your own device before relying on scheduled operations.

## Download

Get the module ZIP from the [GitHub Releases page](https://github.com/Obrox/SSAID-CHANGER/releases).

The optional `Defence.sh` utility is distributed separately from the module ZIP. Check the release assets for its current download.

## Installation

1. Download the SSAID Changer module ZIP from Releases.
2. Open your root manager.
3. Choose the option to install a module from a local ZIP.
4. Select the downloaded ZIP and wait for installation to finish.
5. Reboot the device if your root manager requests it.
6. Open the module's WebUI if your root manager supports the required API.

Do not extract the module ZIP manually unless you are deliberately inspecting its contents.

## First-time setup

1. Install the module and complete any required reboot.
2. Launch each application you want to target at least once.
3. Open the module configuration or supported WebUI.
4. Add the application's package name to the target list.
5. Review the rotation interval and automatic framework-restart setting.
6. Check the daemon status and logs after the first scheduled cycle.

The default configuration targets `com.pubg.imobile`. Change this if you want to target a different package.

## Configuration

The module's `config.sh` file contains the main settings:

| Setting | Default | Meaning |
|---|---:|---|
| `ENABLED` | `1` | Enables the scheduled daemon when set to 1. |
| `INTERVAL` | `3600` | Rotation interval in seconds (3600 seconds = 1 hour). |
| `SOFT_REBOOT_AFTER_ROTATE` | `1` | Requests a framework restart after scheduled rotation when enabled. |
| `TARGET_PACKAGES` | `com.pubg.imobile` | Space-separated package names to target. |
| `SSAID_LENGTH` | `16` | Length of the generated hexadecimal SSAID value. |

Use the WebUI where supported to change settings. If editing the configuration manually, preserve the shell variable names and use valid values. The daemon reads the configuration when it starts and during its operation; restart the daemon if a changed setting is not picked up.

**Important:** A framework restart is not the same as a guaranteed no-reboot operation on every device. The script has fallback behaviour that may request a full device reboot if the framework restart cannot be performed.

## WebUI guide

The WebUI is organised into the following areas:

### Status
Displays daemon and configuration information, including enabled state, interval, automatic restart setting and last rotation. Use refresh to request updated status.

### Settings
Allows you to enable or disable scheduled rotation, change the interval and control automatic framework restart after scheduled rotations.

### Target apps
Lists configured packages. You can add installed third-party apps and remove packages from the target list.

### Actions
- **Rotate now:** Requests an immediate rotation for the configured packages.
- **Start daemon:** Starts the background daemon.
- **Stop daemon:** Stops the background daemon.
- **Soft reboot:** Requests a framework restart. Review the confirmation prompt before proceeding.

A manual **Rotate now** action does not itself guarantee that the new value is immediately loaded by Android framework processes. The WebUI indicates that a framework restart or device reboot may be needed.

## Optional Defence.sh utility

`Defence.sh` is a separate optional utility and is **not included inside the SSAID Changer module ZIP**.

The utility is intended to provide a one-tap workflow using the installed module's rotation engine. Download it only from the project's official [GitHub Releases](https://github.com/Obrox/SSAID-CHANGER/releases) page.

Before running it:

1. Install SSAID Changer first.
2. Confirm the module is present and its scripts are available.
3. Read the script and verify that it refers to the installed module location.
4. Run it through a trusted root-capable file manager only if you understand and accept the actions it performs.
5. Keep a backup and be prepared for a device reboot if the framework restart fallback is triggered.

The utility requires root permission and depends on the installed module's files. Do not treat it as a standalone SSAID changer.

## How the module works

At a high level:

1. The boot service reads the module configuration.
2. If scheduled rotation is enabled, it starts the background daemon.
3. The daemon waits for the configured interval before its first scheduled rotation.
4. For each configured package, the rotation engine looks for an existing SSAID entry for the current Android user.
5. It generates a new hexadecimal value and updates the matching entry.
6. The target application is force-stopped after a successful write.
7. If automatic framework restart is enabled, the scheduled workflow requests a framework restart.

The module works with the SSAID settings store under Android's system user data. System file formats and access controls can vary by Android release and device.

## Project files

| File or folder | Purpose |
|---|---|
| `module.prop` | Root-manager module metadata: ID, name, version, author and description. |
| `customize.sh` | Installer setup, root-manager detection, permissions and default configuration creation. |
| `service.sh` | Boot-time service that reads configuration and starts the daemon when enabled. |
| `changerd.sh` | Main engine for daemon operation, rotation, status and framework-restart actions. |
| `config.sh` | User configuration: enabled state, interval, target packages and restart behaviour. |
| `uninstall.sh` | Stops the module daemon and removes its stored WebUI state. |
| `update.json` | Update metadata used by compatible module update checkers. |
| `CHANGELOG.md` | Version history and implementation notes. |
| `webroot/index.html` | WebUI page structure and controls. |
| `webroot/assets/app.js` | WebUI logic for configuration, status and module actions. |
| `webroot/assets/style.css` | WebUI presentation and styling. |

## Logs and troubleshooting

The daemon writes diagnostic information to `changerd.log` in the module directory. The WebUI also stores operation state in `webroot/state.json`.

### The target app does not appear to change

- Confirm the package name is correct.
- Open the app at least once under the Android user you are targeting.
- Confirm that the package already has an SSAID entry.
- Check the daemon log for write or conversion errors.
- Remember that Android framework processes may need to reload the value.

### The daemon is not running

- Confirm `ENABLED=1` in `config.sh`.
- Check that the module is enabled in your root manager.
- Check the module log and verify that the daemon script has executable permissions.
- Try the WebUI Start daemon action if your environment supports it.

### WebUI does not open or its buttons do not work

- Confirm that your root manager provides the KernelSU `ksu.exec` WebUI API expected by the current JavaScript.
- The installer detecting Magisk or APatch does not mean this WebUI implementation is compatible with those managers.
- Check the root manager's WebUI logs and module installation status.

### A framework restart causes a full reboot

The restart operation includes fallback behaviour. If the framework restart cannot be requested successfully, the script may invoke a full device reboot. Disable automatic restart in the configuration if you do not want scheduled rotations to request this action.

## Uninstallation

1. Open your root manager.
2. Disable or uninstall **Auto SSAID Changer**.
3. Follow the manager's instructions and reboot if requested.

The module's uninstall script stops its daemon and removes its WebUI state file. It does not promise to restore previous SSAID values.

## Important notes

- Use this module only on devices and applications you are authorised to manage.
- Changing an app's SSAID can affect app data, sign-in sessions, device recognition, security checks and services that rely on app identity.
- Keep backups of important data before testing.
- A successful file write does not guarantee that every app or Android service immediately observes the new value.
- Framework restart behaviour differs between devices; a full reboot may occur as a fallback.
- This project is provided as-is. OBROX does not guarantee compatibility with every device, Android build or root-manager release.

---

**Developed and maintained by OBROX.**

[Repository](https://github.com/Obrox/SSAID-CHANGER) · [Releases](https://github.com/Obrox/SSAID-CHANGER/releases)
