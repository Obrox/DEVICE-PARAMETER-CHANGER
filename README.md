# Device Parameter Changer

<p align="center">
  <strong>Android root module · Device-parameter management · Integrated WebUI</strong>
  <br />
  Configure supported app and device parameters from a simple web interface.
  <br /><br />
  <a href="https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases"><img src="https://img.shields.io/github/v/release/Obrox/DEVICE-PARAMETER-CHANGER?display_name=tag&style=for-the-badge" alt="Latest release" /></a>
  <a href="https://github.com/Obrox/DEVICE-PARAMETER-CHANGER"><img src="https://img.shields.io/badge/platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" /></a>
  <a href="https://github.com/Obrox/DEVICE-PARAMETER-CHANGER"><img src="https://img.shields.io/badge/root-KernelSU%20%7C%20APatch-blue?style=for-the-badge" alt="KernelSU and APatch" /></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#compatibility">Compatibility</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#webui-preview">WebUI preview</a> ·
  <a href="#verification">Verification</a>
</p>

---

## Overview

**Device Parameter Changer (DPC)** is an Android root module for managing selected per-app SSAID settings and other device-parameter options through an integrated WebUI.

The available controls depend on the installed build. Review the release notes before installing so you know which options are included in that version.

## Features

| Component | Description |
|---|---|
| **Per-app SSAID** | App-specific selection and manual controls. |
| **Device serial** | Serial-number configuration component in the v1.2.0 build. |
| **Wi-Fi MAC** | MAC randomizer and custom-MAC configuration described in the v1.2.0 changelog. |
| **WebUI** | Module status, configuration and available manual actions. |
| **Daemon** | v1.2.0 includes improvements to daemon scheduling and status handling. |


## Compatibility

| Requirement | Support |
|---|---|
| Android | Android device with root access |
| KernelSU | Supported |
| APatch | Supported when its WebUI implementation is compatible with the required KernelSU interface |
| Magisk | **Current WebUI not supported** |

The installer can identify KernelSU, APatch and Magisk. The current WebUI relies on the KernelSU `ksu.exec` interface. Magisk does not provide this same interface, so the current WebUI is not supported on Magisk.

**Before you begin:** The app you want to manage must have been opened at least once.

## Download

<p align="center">
  <a href="https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases"><img src="https://img.shields.io/badge/Download-Releases-2ea44f?style=for-the-badge&logo=github" alt="Download from GitHub Releases" /></a>
</p>

Get the module ZIP from the **[GitHub Releases page](https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases)**. Always choose the release you intend to install and read its changelog.

**Note:** `Defence.sh` is a separate optional download and is not included in the v1.2.0 review ZIP. Review any separately distributed helper script before running it with root permission.

## Installation

1. Download the module ZIP from the appropriate release.
2. Open KernelSU or a compatible APatch environment.
3. Install the ZIP as a module.
4. Reboot if your root manager asks you to.
5. Open the Device Parameter Changer WebUI.

## Getting started

1. Open the app you intend to manage at least once.
2. Launch Device Parameter Changer's WebUI.
3. Review the controls available in your installed build.
4. Configure and save the settings you need.

**No app is preselected by default.** Choose only apps and devices you are authorised to manage.

## WebUI preview

<p align="center">
  <img src="webui-v1.2.0.jpg" alt="Device Parameter Changer v1.2.0 WebUI screenshot" width="800" />
</p>

<p align="center"><sub>Device Parameter Changer · v1.2.0 WebUI</sub></p>

## Verification

Release assets may include a SHA-256 checksum manifest and a Sigstore signature bundle. When a signature bundle is provided, verify the signature **before** trusting the checksum manifest, then verify the downloaded files against that manifest.

### Historical v1.0 release

The v1.0 signature was created before the repository was renamed. Its signing identity therefore contains the former repository path.

To verify the original v1.0 release, download these files from the **[v1.0 release](https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases/tag/v1.0)** into one folder:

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

The former repository path in the identity check is intentional: it matches the identity recorded in the historical v1.0 signature. Do not change it when verifying that original signature.

For later releases, follow the signing identity and verification instructions published for that specific release. Do not assume that the historical v1.0 identity applies to later releases.

Signature verification requires Cosign. Checksum verification alone does not prove who published the manifest. Do not install files if signature or checksum verification fails.

## Troubleshooting

<details>
  <summary><strong>The WebUI does not open</strong></summary>

  - Confirm that your root manager supports the required KernelSU WebUI API.
  - The current WebUI is not supported on Magisk.
  - Check the module log for errors.
</details>

<details>
  <summary><strong>A setting is missing</strong></summary>

  - Confirm that you installed the intended release.
  - Review that release's changelog and documentation.
  - Available options can differ between module builds.
</details>

## Uninstallation

Remove the module through your root manager and reboot if requested.

Uninstalling the module does not necessarily restore earlier system or app settings. Back up important data before making changes.

## Important information

Changing device or app identifiers can affect sign-in sessions, app data, device recognition and service functionality. It may also conflict with app, platform or service policies.

Use this module only on devices and apps you are authorised to manage. Back up important data before testing.


## Disclaimer

Device Parameter Changer is provided for **educational, research and legitimate device-administration purposes only**. The project does not encourage or endorse unauthorised access, identity misuse, fraud, evasion of bans or restrictions, circumvention of security controls, or violation of any application, platform or service terms.

You are solely responsible for how you use, modify and distribute this software. Use it only on devices and applications you own or are explicitly authorised to manage, and comply with all applicable laws, regulations and third-party terms. The authors and contributors are not responsible for misuse, damage, data loss, account restrictions or other consequences arising from use of the project.

This disclaimer describes the project's intended use; it does **not** grant permission for unlawful activity or guarantee immunity from legal claims or liability.

---

<p align="center">
  <strong>OBROX</strong>
  <br />
  <a href="https://github.com/Obrox/DEVICE-PARAMETER-CHANGER">Repository</a> ·
  <a href="https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases">Releases</a>
</p>
