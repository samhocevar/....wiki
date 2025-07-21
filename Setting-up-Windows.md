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

## Security updates

First make sure everything is up-to-date in Windows Update. May require more reboots.

## Mount volumes

If there are extra drives on the system, use `mountvol` to mount them to directories instead of drive letters.

## Create main user with alternate profile directory

(TODO)

## Configure sane behaviour

Change Visual Studio installer behaviour:
 - documentation at <https://learn.microsoft.com/en-us/visualstudio/install/configure-policies-for-enterprise-deployments>
 - disable package cache:
   - `reg add HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\VisualStudio\Setup /v KeepDownloadedPayloads /t REG_DWORD /d 0`
 - disable installer sounds:
   - `reg add HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\VisualStudio\Setup /v DisableSound /t REG_DWORD /d 1`

## Software installation

# Misc notes

## General housekeeping

MSYS2 pacman cache cleanup:
 - install `pacman-contrib`
 - remove all cached packages except for the last version: `paccache -k1 -r`
 - remove all cached packages for uninstalled software: `paccache -k0 -u -r`

Change a USB device’s friendly name to avoid confusion: https://superuser.com/a/549079/71253

Remove huge files in `System Volume Information`: https://superuser.com/a/1761943/71253