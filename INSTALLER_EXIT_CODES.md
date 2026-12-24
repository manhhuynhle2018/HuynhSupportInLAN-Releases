# HuynhSupportInLAN Store EXE Installer — Exit Code Reference

This document describes the exit codes returned by the HuynhSupportInLAN Microsoft Store x64 installer.

## Installer technology

The Store package is an Inno Setup standalone EXE. Microsoft Store invokes it with silent-install parameters. The installer is designed not to download application binaries or dependencies during installation.

## Microsoft Store return-code mapping

| Store scenario | EXE return code | Mapping guidance |
|---|---:|---|
| Installation cancelled by user | 2, 5 | Inno Setup cancellation codes. Silent installation normally prevents the ordinary wizard cancellation path. |
| Application already exists | Not mapped | The installer reuses the existing product AppId and install directory to upgrade an existing installation. An existing installation is not an error. |
| Installation already in progress | Not mapped | No dedicated, verified Inno Setup return code is currently assigned to this scenario. |
| Disk space is full | Not mapped | Inno Setup code 4 is a general fatal installation error, not a disk-space-only code. |
| Reboot required after successful installation | 3010 | Used only with /RESTARTEXITCODE=3010 together with /NORESTART. |
| Network failure | Not mapped | The package is standalone/offline and does not download application files during installation. |
| Package rejected by device security policy | Not mapped | No dedicated installer return code is assigned to Windows security-policy rejection. |
| Installation successful | 0 | Inno Setup completed successfully. |

Do not assign a generic failure code to a more specific Store scenario unless that code reliably identifies the scenario.

## Inno Setup exit codes

| Code | Meaning |
|---:|---|
| 0 | Setup completed successfully. |
| 1 | Setup failed to initialize. |
| 2 | User cancelled before the actual installation started. |
| 3 | Fatal error while preparing to enter the installation phase. |
| 4 | Fatal error during the installation phase. |
| 5 | User cancelled during installation or chose Abort in an error dialog. |
| 6 | Setup was forcefully terminated by the debugger. |
| 7 | Setup determined that it cannot proceed. |
| 8 | Setup cannot proceed and a restart is required to correct the blocking condition. This is not a successful installation/reboot-required result. |
| 3010 | Custom restart exit code configured for a successful installation that requires a restart. |

For miscellaneous errors, retain the actual returned code and use this document to identify the category. Do not interpret all non-zero codes as success.

## Silent-install command

    /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /CLOSEAPPLICATIONS /RESTARTEXITCODE=3010

The switches are documented by Inno Setup. /RESTARTEXITCODE=3010 is paired with /NORESTART; it reports a restart requirement after successful installation without initiating an automatic restart.

## Troubleshooting

- Codes 1, 3, 4, 7, and 8 indicate an installation failure or a condition that prevents installation. Review the installation log and Windows event records.
- Code 4 is not enough to conclude that disk space is the cause. Check the target drive's free space and the setup log.
- A network error during download should be investigated before the installer is launched; the package itself is standalone.
- If installation is blocked by Smart App Control, Windows Defender Application Control, AppLocker, or another organization policy, the device administrator should review the applicable policy and event logs.

## Official references

- Microsoft Store EXE/MSI package fields and installer handling: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/upload-app-packages
- Inno Setup setup exit codes: https://jrsoftware.org/ishelp/topic_setupexitcodes.htm
- Inno Setup command-line parameters: https://jrsoftware.org/ishelp/topic_setupcmdline.htm

The return-code mapping should be updated only when installer behavior changes and is verified against a test installation.