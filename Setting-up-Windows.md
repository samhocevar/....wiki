# Prerequisites

## BIOS/firmware configuration

 * Restore on AC Power Loss → **Power On**
 * Bootup Num-Lock → **Off** (messes with ThinkPad keyboards)
 * Full Screen Logo → **Off**
 * Virtualization (VT-x or AMD-V) → **Enabled**

## Partitioning

A typical Windows development machine will use more than 300 GiB; so at least 400 GiB is recommended (see notes about [[Windows Disk Usage]]).

⚠️ make sure to use UEFI and not legacy BIOS

⚠️ install Windows before Linux to avoid bootloader issues

# Install Windows

## Create installation media

From Windows:
- download and run Media Creation Tool from <https://www.microsoft.com/fr-fr/software-download/windows11>
- select United Kingdom English for the language (will have 24-hour clock by default, Monday as 1st week day, etc.)

## Boot the installer

⚠️ make sure to disconnect network cable to avoid using a Microsoft account

In the standard installer:
- Language settings
  - Language to install: **English (United Kingdom)**
  - Time and currency format: **English (Ireland)** (to get the € symbol and 24-hour time format)
- Keyboard settings
  - Keyboard or input method: **US**
- Select Image
  - Choose **Windows 11 Pro**

Bypass Microsoft account requirement (documentation from https://www.tomshardware.com/how-to/install-windows-11-without-microsoft-account):
 - after the first reboot, open a terminal with **Shift+F10** and type `OOBE\BYPASSNRO`. This will reboot again.
 - after the second reboot, open a terminal and type `ipconfig /release` to disable Internet.

⚠️ do not create the main Windows account yet, choose something like “admin” first

# After Windows is installed

## Updates

First make sure everything is up-to-date in Windows Update. May require more reboots.

Update PowerShell help documentation:

    Update-Help

## Mount volumes

If there are extra drives on the system, use `mountvol` to mount them to directories instead of drive letters.

## Create main user with alternate profile directory

(TODO)

## Configure sane behaviour

### Set clock to UTC

    Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" RealTimeIsUniversal 1

### Set dark mode

    $key = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize"
    Set-ItemProperty "$key" AppsUseLightTheme 0
    Set-ItemProperty "$key" SystemUsesLightTheme 0

### Fix start menu, hidden files, etc.

    $key = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer"
    Set-ItemProperty "${key}\Advanced" DontPrettyPath 1
    Set-ItemProperty "${key}\Advanced" Hidden 1
    Set-ItemProperty "${key}\Advanced" HideDrivesWithNoMedia 0
    Set-ItemProperty "${key}\Advanced" HideFileExt 0
    Set-ItemProperty "${key}\Advanced" ShowSuperHidden 1
    Set-ItemProperty "${key}\Advanced" TaskbarAl 0
    Set-ItemProperty "${key}\CabinetState" FullPath 1

    $key = "HKCU:\Software\Policies\Microsoft\Windows\Explorer"
    Set-ItemProperty "$key" ShowRunAsDifferentUserInStart 1

### Enable developer mode and sudo

    Set-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock" AllowDevelopmentWithoutDevLicense 1
    # 1: open new window; 2: disable input; 3: inline
    # https://learn.microsoft.com/en-us/windows/advanced-settings/sudo/
    Set-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Sudo" Enabled 3

### Disable Visual Studio package cache and installer sounds

Documentation at <https://learn.microsoft.com/en-us/visualstudio/install/configure-policies-for-enterprise-deployments>

    $key = "HKLM:\SOFTWARE\Policies\Microsoft\VisualStudio\Setup"
    if (!(Test-Path "$key")) { New-Item -Force "$key" }
    Set-ItemProperty "$key" KeepDownloadedPayloads 0
    Set-ItemProperty "$key" DisableSound 1

## Software installation

Most software can now be installed using WinGet.

### Install winget

    Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe
    Add-AppxPackage -Path https://cdn.winget.microsoft.com/cache/source.msix
    winget upgrade --all

### Uninstall bloat

    winget uninstall "Copilot"
    winget uninstall "Microsoft 365 Copilot"
    winget uninstall "Microsoft Bing"
    winget uninstall "Microsoft News"
    winget uninstall "Microsoft Web Experience Pack"

### Install Visual Studio

    winget install --scope machine Microsoft.VisualStudio.2022.Professional

Suggested workloads:
- .NET desktop development
- Desktop development with C++
- WinUI application development
- Mobile development with C++
- Game development with C++
- Linux, Mac, and embedded development with C++

### Install Git

    winget install --scope machine Git.MinGit
    winget install --scope machine GitHub.GitLFS
    winget uninstall --scope machine Git.Git

### Install others (global)

    winget install --scope machine Microsoft.NuGet
    winget install --scope machine Python.Python.3.13

    winget install --scope machine IDRIX.VeraCrypt
    winget install --scope machine WinFsp.WinFsp
    winget install --scope machine WireGuard.WireGuard

    winget install --scope machine AntibodySoftware.WizTree
    winget install --scope machine Mozilla.Thunderbird
    winget install --scope machine Mozilla.Firefox
    winget install --scope machine SamHocevar.WinCompose

### Install game stores

    winget install --scope machine Valve.Steam
    winget install --scope machine EpicGames.EpicGamesLauncher

⚠️ Optionally, move the game locations to a different drive or mount point and create symlinks; for instance:

    mklink /j "C:/Program Files (x86)/Steam/steamapps" "C:/Shared/games/steam"
    mklink /j "C:/Program Files/Epix Games" "C:/Shared/games/epic"

### Install others (per-user)

    winget install Discord.Discord
    winget install WhatsApp
    winget install Telegram.TelegramDesktop
    winget install OpenWhisperSystems.Signal
    winget install SlackTechnlogies.Slack

## MSYS2 installation

    winget install MSYS2.MSYS2 -l "C:/Program Files/MSYS2"

# Misc notes

## Tweaks

For USB drives, especially SSDs, that are not meant to be removed: open `devmgmt.msc` and set Removal Policy to “Better Performance”.

## General housekeeping

MSYS2 pacman cache cleanup:
 - install `pacman-contrib`
 - remove all cached packages except for the last version: `paccache -k1 -r`
 - remove all cached packages for uninstalled software: `paccache -k0 -u -r`

Change a USB device’s friendly name to avoid confusion: https://superuser.com/a/549079/71253

Remove huge files in `System Volume Information`: https://superuser.com/a/1761943/71253