# Installation

This page covers how to download and install NeXroll on Windows.

## Download

Download the latest `NeXroll_Installer.exe` from the [GitHub Releases](https://github.com/JFLXCLOUD/NeXroll/releases) page.

## System Requirements

- Windows 10/11 x64
- FFmpeg for thumbnail generation (can be installed via the installer)
- Network access to your Plex or Jellyfin server
- No Python required on user machines

## Installation Steps

1. **Run the Installer**
   - Double-click `NeXroll_Installer.exe`
   - Administrator privileges are recommended

2. **Choose Installation Options**
   - **Install Location**: Default is `C:\Program Files\NeXroll`
   - **Preroll Storage Directory**: Choose where to store preroll videos (can be on any drive)

3. **Select Optional Components**
   - **Install as Windows Service** (`NeXrollService`): Allows NeXroll to run in the background
   - **Plex Stable Token Setup**: Runs the token setup helper
   - **Start with Windows**: Adds the tray app to startup
   - **Install FFmpeg via winget**: Required for thumbnail generation
   - **Windows Firewall Rule**: Allows inbound TCP connections on port 9393

4. **Complete Installation**
   - The installer will create Start Menu shortcuts and a desktop shortcut
   - After installation, you can access NeXroll from the Start Menu or desktop

## What's Installed

After installation, you'll have:

- `NeXroll.exe` — The main web application (FastAPI + bundled frontend)
- `NeXrollService.exe` — Optional Windows Service wrapper
- `NeXrollTray.exe` — System tray app with quick actions
- `setup_plex_token.exe` — Helper to obtain a stable Plex token

Start Menu shortcuts are created for:
- NeXroll
- NeXroll Tray
- Uninstall NeXroll

## Post-Installation

After installation:

1. Open NeXroll from the Start Menu or desktop shortcut
2. Visit http://localhost:9393 in your web browser
3. Proceed to [[Getting Started]] for initial setup

## Upgrade

To upgrade NeXroll:

1. Download the newer `NeXroll_Installer.exe`
2. Run it over the existing installation
3. Your configured preroll storage path and data are preserved

## Uninstall

To uninstall NeXroll:

- Use "Uninstall NeXroll" from the Start Menu
- Or go to Settings → Apps → Apps & features → NeXroll → Uninstall

**Note**: The uninstaller removes the service and shortcuts, but your preroll storage directory is not deleted.

## Troubleshooting Installation

- If the installer fails, try running as administrator
- Ensure no antivirus software is blocking the installation
- Check that winget is available if installing FFmpeg

For more troubleshooting, see [[Troubleshooting]].