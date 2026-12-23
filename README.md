# HuynhSupportInLAN

**IT Support · LAN/NAS & Printer Repair · IP Camera Management · Printer Rental**

HuynhSupportInLAN is a Windows desktop utility for IT support teams and businesses managing local networks, shared printers, NAS devices, IP cameras and rented printer fleets.

## Official download

The first public installer will be published after the release signing configuration and clean-machine validation are complete.

**Latest Windows x64 installer**

[Download HuynhSupportInLAN Setup](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases/latest/download/HuynhSupportInLAN_Setup_x64.exe)

**Latest signed update manifest**

[update-manifest.json](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases/latest/download/update-manifest.json)

The links above become active after the first successful public release. Do not use private GitHub Actions artifacts as customer download links.

## Installation

1. Download the official Setup EXE from the latest release.
2. Run the installer on Windows 10/11 x64.
3. Follow the setup wizard.
4. Launch HuynhSupportInLAN from the Start menu or Desktop shortcut.

Python is not required on customer computers.

## Updates

HuynhSupportInLAN includes an Update Center. When the stable update channel is activated, the application checks for updates and verifies the Ed25519-signed manifest and installer SHA-256 before offering installation.

Internet access is required to check or download updates. Supported local/offline features can continue to operate without a cloud AI subscription.

## Release history and verification

- [All official releases](https://github.com/manhhuynhle2018/HuynhSupportInLAN-Releases/releases)
- Every release includes a versioned installer and release notes.
- The fixed installer link always points to the latest stable Setup.
- The updater validates the signed manifest, installer size and SHA-256 before installation.

## Support

For installation issues or product support, use the support contact provided with your purchase.

## Security notice

- This repository contains public release assets only; it does not contain the private application source.
- Download installers only from this repository's Releases page.
- Optional AI models may have separate download, hardware and license requirements.
- If the Windows installer is not Authenticode-signed, Windows may show an Unknown Publisher or SmartScreen warning. A verified update manifest protects the updater's download integrity but is not a substitute for Windows code signing.
