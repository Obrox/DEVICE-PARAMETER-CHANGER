# Device Parameter Changer

An Android root module for managing selected per-app SSAID settings and other device-parameter options through a WebUI. Available features depend on the installed build.

## Features

- Per-app SSAID selection and manual controls.
- Serial-number configuration component in the v1.2.0 review build.
- Wi-Fi MAC randomizer and custom-MAC configuration described in the v1.2.0 changelog.
- WebUI status, configuration and available manual actions.

The maintainer reports that serial-number, SSAID and Wi-Fi MAC changes were tested successfully on one device. This is a device-specific test report, not a guarantee of compatibility across devices or Android versions.

Scheduled-operation and soft-reboot settings are build-dependent. Their configuration in the v1.2.0 review archive is still under review; do not assume these options are fully available or enabled.

## Requirements

- Android device with root access.
- KernelSU or APatch for the current WebUI.
- The app you want to manage must have been opened at least once.

The installer can identify KernelSU, APatch and Magisk. However, the current WebUI relies on the KernelSU `ksu.exec` interface, which is supported by KernelSU and compatible APatch WebUI implementations. Magisk does not provide this same interface, so the WebUI is not supported on Magisk.

## Download

Download published module ZIPs from the [Releases page](https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases).

`Defence.sh` is a separate optional download and is not included in the v1.2.0 review ZIP. Review any separately distributed helper script before running it with root permission.

## Verify release files

Release assets may include a SHA-256 checksum manifest and a Sigstore signature bundle. Verify the signature **before** trusting the checksum file, then verify the downloaded release files against that manifest.

### Historical v1.0 release

The v1.0 signature was created before the repository was renamed. Its signing identity therefore contains the former repository path. To verify the original v1.0 release, download these files from the [v1.0 release](https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases/tag/v1.0) into one folder:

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

For future releases, use the signing identity and verification instructions published for that specific release. Do not assume that the historical v1.0 identity applies to later releases.

Signature verification requires Cosign; checksum verification alone does not prove who published the manifest. Do not install files if signature or checksum verification fails.

## Installation

1. Download a published module ZIP from the appropriate release.
2. Open KernelSU or APatch and install the ZIP as a module.
3. Reboot if your root manager asks you to.
4. Open the module's WebUI.

## Getting started

1. Open the app you intend to manage at least once.
2. Open Device Parameter Changer's WebUI.
3. Review the available settings for your installed build.
4. Save your settings.

**No app is preselected by default.** Choose only apps and devices you are authorised to manage.

## Settings

The available settings depend on the installed module build. Check the WebUI and the changelog for the exact options supported by that release; do not assume settings described for one version exist in another.

## WebUI

The WebUI provides module status, configuration and available manual actions. The current WebUI requires the KernelSU API or a compatible APatch WebUI implementation. Magisk is not supported by this WebUI.

### Screenshot — v1.2.0

![Device Parameter Changer v1.2.0 WebUI](webui-v1.2.0.jpg)

## Troubleshooting

**The WebUI is not working**
- Confirm that the installed root manager supports the required KernelSU WebUI API.
- The current WebUI is not supported on Magisk.
- Check the module log for errors.

**A setting does not appear**
- Confirm that you installed the intended release.
- Review that release's changelog and documentation; options can differ between versions.

## Uninstall

Remove the module through your root manager and reboot if requested. Uninstalling the module does not necessarily restore earlier system or app settings. Back up important data before making changes.

## Important note

Changing device or app identifiers can affect sign-in sessions, app data, device recognition and service functionality. It may also conflict with app, platform or service policies. Use the module only on devices and apps you are authorised to manage. Back up important data before testing.

---

**OBROX** · [GitHub Repository](https://github.com/Obrox/DEVICE-PARAMETER-CHANGER) · [Releases](https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases)
