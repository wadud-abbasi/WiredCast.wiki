## Before installing

Use Windows x64 with .NET Framework 4.8. Setup needs an internet connection and downloads about 500 MB of verified dependencies. Install Apple Devices for USB trust and keyboard or mouse control. Basic LAN mirroring works without Developer Mode.

## Install or upgrade

1. [Download the Windows installer](https://github.com/wadud-abbasi/WiredCast/releases/download/v1.0.3/WiredCast-Setup-1.0.3-x64.exe) and [SHA256SUMS.txt](https://github.com/wadud-abbasi/WiredCast/releases/download/v1.0.3/SHA256SUMS.txt). The installer is unsigned. In PowerShell, run the command below from the download folder. Compare the hash with the entry for the same filename before continuing.

   ```powershell
   Get-FileHash .\WiredCast-Setup-1.0.3-x64.exe -Algorithm SHA256
   ```

2. If upgrading, right-click WiredCast near the clock and choose Exit WiredCast. Exit any separately launched KVM sessions. This disconnects active mirrors and releases USB sharing.
3. Run the installer. Select Yes for on-demand USB internet sharing or No to approve sharing each time. Selecting No on an upgrade removes the optional service.
4. Approve Windows setup. The on-demand service runs only during automatic USB network setup. Manual USB driver or mode changes can still require administrator approval.
5. Open WiredCast from Start and [choose a connection](https://github.com/wadud-abbasi/WiredCast/wiki/Connections). At the next sign-in WiredCast starts in the tray by default. [Change startup behavior](https://github.com/wadud-abbasi/WiredCast/wiki/Windows-and-startup) from the tray menu.

![WiredCast notification area menu](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/tray.png)

## ZIP installation

Download the named Windows ZIP from [Releases](https://github.com/wadud-abbasi/WiredCast/releases/tag/v1.0.3), check its SHA-256 digest, extract the entire folder and run `Install.cmd`. The ZIP includes compiled programs. GitHub's automatic source archives require a [developer build](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Build.md).

## Installed files

Setup puts the program and local reference files in `%ProgramFiles%\WiredCast\1.0.3`. Preferences stay in your Windows profile. Open Help from the tray to read the guide, [FAQ](https://github.com/wadud-abbasi/WiredCast/wiki/Frequently-asked-questions) or [documentation index](https://github.com/wadud-abbasi/WiredCast/wiki/Documentation) in your default browser. Open logs folder uses File Explorer.

## Uninstall

1. Select Exit WiredCast in the notification area and exit any standalone KVM sessions.
2. Open Windows Settings and select Apps.
3. Open Installed apps, find WiredCast and choose Uninstall.

Uninstalling does not revoke iPad trust or remove pairing records.
