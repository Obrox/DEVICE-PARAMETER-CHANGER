# SSAID Changer

A simple Android root module for managing per-app SSAID rotation. It supports scheduled rotation and manual actions through the WebUI.

## Features

- Automatic rotation at a configurable interval.
- Manual **Rotate now** action.
- Add or remove apps from the target list.
- Optional Android framework restart after scheduled rotations.
- Module status and recent activity in the WebUI.

## Requirements

- Android device with root access.
- KernelSU or APatch for the current WebUI.
- The app you want to manage must have been opened at least once.

The installer can identify KernelSU, APatch and Magisk. However, the current WebUI relies on the KernelSU `ksu.exec` interface, which is supported by KernelSU and compatible APatch WebUI implementations. Magisk does not provide this same interface, so the WebUI is not supported on Magisk.

## Download

Download the module ZIP from the [Releases page](https://github.com/Obrox/SSAID-CHANGER/releases).

`Defence.sh` is a separate optional download and is not included in the module ZIP.

## Verify release files

The release includes a SHA-256 checksum manifest and a Sigstore signature bundle. Verify the signature **before** trusting the checksum file, then verify the downloaded release files against that manifest.

Download these files from the same GitHub release into one folder:

- `ssaid-changer-v1.0.zip`
- `Defence.sh`
- `SHA256SUMS.txt`
- `SHA256SUMS.txt.sigstore.json`

On a computer or supported Linux environment with Cosign and `sha256sum` installed, run:

```bash
cosign verify-blob SHA256SUMS.txt \
  --bundle SHA256SUMS.txt.sigstore.json \
  --certificate-identity-regexp '^https://github.com/Obrox/SSAID-CHANGER/.github/workflows/sign-checksums.yml@refs/heads/main$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'

sha256sum -c SHA256SUMS.txt
```

The first command verifies that the manifest was signed by the expected GitHub Actions workflow identity. The second checks that the downloaded ZIP and script match the signed manifest. Do not install the files if either command reports a verification failure.

Signature verification requires Cosign; checksum verification alone does not prove who published the manifest.

## Installation

1. Download the module ZIP.
2. Open KernelSU or APatch and install the ZIP as a module.
3. Reboot if your root manager asks you to.
4. Open the module's WebUI.

## Getting started

1. Open the app you intend to manage at least once.
2. Open SSAID Changer's WebUI.
3. Select an installed app and add it to the target list.
4. Set your preferred rotation interval.
5. Save your settings.

**No app is preselected by default.** Choose only apps and devices you are authorised to manage.

## Settings

| Option | Default | Description |
|---|---:|---|
| Scheduled rotation | On | Turns automatic rotation on or off. |
| Interval | 3600 seconds | Time between scheduled rotations (1 hour by default). |
| Auto soft reboot | On | Requests a framework restart after scheduled rotation. |
| Target apps | None | Select apps through the WebUI. |

## WebUI

The WebUI has four main sections:

- **Status** – check whether the daemon is running and view the last rotation.
- **Settings** – change the interval and automatic restart option.
- **Target apps** – add or remove installed apps.
- **Actions** – rotate now, start or stop the daemon, or request a soft reboot.

A manual rotation may require a framework restart or device reboot before Android and the app pick up the new value.

## Defence.sh

`Defence.sh` is an optional helper distributed separately from the module. Review the script before running it with root permission. Depending on the device, a framework restart attempt may fall back to a full reboot.

## Troubleshooting

**The app's ID does not seem to change**
- Confirm that the selected package is correct.
- Open the app at least once before adding it.
- Check the module log for errors.
- A restart may be needed before the app sees the new value.

**The daemon is not running**
- Make sure the module is enabled.
- Check that scheduled rotation is turned on.
- Try starting the daemon from the WebUI.

**The WebUI is not working**
- The current WebUI requires the KernelSU API or a compatible APatch WebUI implementation.
- Magisk is not supported by this WebUI.

## Uninstall

Remove the module through your root manager and reboot if requested. Uninstalling the module does not restore earlier SSAID values.

## Note

Changing an app's SSAID can affect sign-in sessions, app data and device recognition. It may also conflict with app or service policies. Use the module only on devices and apps you are authorised to manage. Back up important data before testing.

---

**OBROX** · [GitHub Repository](https://github.com/Obrox/SSAID-CHANGER) · [Releases](https://github.com/Obrox/SSAID-CHANGER/releases)
