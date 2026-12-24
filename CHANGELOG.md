# Changelog

## v1.2.0 — review build (not yet published)

The supplied v1.2.0 review archive lists the following changes:

- Adds a Wi-Fi MAC configuration interface, including randomization and a custom-address field.
- Adds a WebUI card for MAC settings and a current-address readout.
- Removes the Bluetooth MAC toggle.
- Updates the module version to `v1.2.0` (versionCode `1020000`).
- Includes daemon timing, process-management, logging, and soft-reboot behavior changes.
- Includes SSAID storage-handling and WebUI changes.

The archive changelog describes these items; this entry does not independently certify that every behavior works across devices, Android versions, or root environments.

### Maintainer test report

The maintainer reports that, on one test device, the supplied build changed the serial number, SSAID, and Wi-Fi MAC address successfully. This is a single-device test report, not a compatibility guarantee.

### Items requiring review

- Scheduled-operation and soft-reboot settings are not consistently represented in the supplied archive's configuration, so their availability and default behavior should not be assumed.
- The supplied archive's updater metadata still identifies v1.0 and uses the old repository URL.
- The supplied archive does not contain the separate `Defence.sh` asset.
- The review archive has not been published as a GitHub release.

## v1.0

See the historical [v1.0 release](https://github.com/Obrox/DEVICE-PARAMETER-CHANGER/releases/tag/v1.0) and its accompanying release assets for the original release notes and integrity-verification material.
