# HuynhSupportInLAN

**IT Support · LAN/NAS & Printer Repair · IP Camera Management · Printer Rental**

HuynhSupportInLAN is a Windows desktop utility for IT support teams and businesses managing local networks, shared printers, NAS devices, IP cameras and rented printer fleets.

## Official download — V6.2.2

**[Download HuynhSupportInLAN Setup for Windows x64](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases/latest/download/HuynhSupportInLAN_Setup_x64.exe)**

- Current stable version: **6.2.2**
- Release date: **23 December 2026**
- Installer: `HuynhSupportInLAN_Setup_x64.exe`
- Platform: Windows 10/11 x64
- Python is not required on customer computers.

[View V6.2.2 release notes and file verification](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases/tag/v6.2.2)

### What's new in V6.2.2

- **Correct runtime version reporting:** the release version is stamped directly into the application before build, instead of relying on a build-machine environment variable at customer runtime.
- **Consistent version identity:** the main window, Update Center and Windows executable metadata report the same release version.
- **Regression protection:** tests verify runtime and Windows metadata stamping and reject invalid or ambiguous source layouts.

### V6.2.1 TLS compatibility retained

- Update Center uses an explicit TLS context backed by the Windows native certificate store through truststore/CryptoAPI.
- Manifest checks and installer downloads require valid certificates and hostname verification; TLS 1.2 is the minimum.
- No insecure TLS bypass is used. Ed25519 manifest verification, exact installer size and SHA-256 checks remain enforced.
- Windows CI performs a live HTTPS request to the stable signed manifest before release.

### V6.2.0 features retained

- **Printer Rental PRO:** one contract can cover multiple in-stock printers with a shared per-device allowance/rate template and a contract-level fixed fee.
- **Printer fleet intelligence:** usage normalization to pages/day, timezone-aware meter dates, counter-reset separation and advisory outlier detection.
- **Camera Intelligence PRO:** explainable camera-candidate ranking from ONVIF, RTSP and management-port evidence.
- **Camera health metrics:** repeated private-LAN/VPN TCP probes with availability, median latency, jitter and p95 reporting.

Camera candidate scores are not probabilities or proof that a device is a camera. TCP health checks do not authenticate RTSP, decode video or verify recording.

## Installation

1. Download the official Setup EXE using the link above.
2. Run the installer on Windows 10/11 x64.
3. Follow the setup wizard.
4. Launch HuynhSupportInLAN from the Start menu or Desktop shortcut.

The installer is not Authenticode-signed. Windows may display an Unknown Publisher or SmartScreen warning. The update manifest is separately authenticated with the product's pinned Ed25519 key, and the installer bytes are verified against the signed SHA-256 and exact file size before an update is offered.

## Automatic updates

The stable Update Center uses this feed:

- Manifest URL: [update-manifest.json](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases/latest/download/update-manifest.json)
- Checks for newer stable versions when online.
- Uses Windows system certificate trust through the V6.2.1 TLS implementation.
- Verifies the Ed25519 signature, HTTPS URL, exact installer size and SHA-256 before offering an update.
- Requires user confirmation before running the installer.
- V6.2.2 declares `minimum_version: 6.0.0`.

The stable installer alias is unchanged from previous releases.

## Release history

[View all official HuynhSupportInLAN releases](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases)

Each stable release includes a versioned installer, a fixed-name latest installer alias, a signed update manifest and release notes.

## Support

For installation issues or product support, use the support contact provided with your purchase.

## Security notice

- This repository contains public release assets only; the source code remains in a separate private repository.
- Download installers only from this repository's Releases page.
- Optional AI models may have separate download, hardware and license requirements.
- Never install copies obtained from unofficial mirrors.
