# HuynhSupportInLAN

**IT Support · LAN/NAS & Printer Repair · IP Camera Management · Printer Rental**

HuynhSupportInLAN is a Windows desktop utility for IT support teams and businesses managing local networks, shared printers, NAS devices, IP cameras and rented printer fleets.

## Official download — V6.0.0

**[Download HuynhSupportInLAN Setup for Windows x64](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases/latest/download/HuynhSupportInLAN_Setup_x64.exe)**

- Current stable version: **6.0.0**
- Release date: **23 December 2026**
- Installer: `HuynhSupportInLAN_Setup_x64.exe`
- Platform: Windows 10/11 x64
- Python is not required on customer computers.

[View V6.0.0 release notes and file verification](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases/tag/v6.0.0)

## Installation

1. Download the official Setup EXE using the link above.
2. Run the installer on Windows 10/11 x64.
3. Follow the setup wizard.
4. Launch HuynhSupportInLAN from the Start menu or Desktop shortcut.

The installer is not Authenticode-signed yet. Windows may display an Unknown Publisher or SmartScreen warning. The update manifest is separately authenticated with the product's pinned Ed25519 key and the installer bytes are verified against the signed SHA-256 and file size.

## Automatic updates

V6.0.0 includes the configured stable Update Center:

- Manifest URL: [update-manifest.json](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases/latest/download/update-manifest.json)
- Checks for newer stable versions when online.
- Verifies the Ed25519 signature, HTTPS URL, exact installer size and SHA-256 before offering an update.
- Requires user confirmation before running the installer.
- Future releases will be published to this repository by the private source repository's Windows release workflow.

Internet access is required to check or download updates. Supported local/offline features can continue to operate without a cloud AI subscription.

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
