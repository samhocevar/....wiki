# Prerequisites

## BIOS/firmware configuration

 * Restore on AC Power Loss → *Power On*
 * Bootup Num-Lock → *Off*
 * Full Screen Logo → *Off*
 * Virtualization (VT-x or AMD-V) → *Enabled*

## Partitioning

See notes about [[Windows Disk Usage]].

⚠️ make sure to use UEFI and not legacy BIOS

# Install Windows

## Create installation media

From Windows:
- download Media Creation Tool from <https://www.microsoft.com/fr-fr/software-download/windows11>
- select United Kingdom English for the language (will have 24-hour clock by default, Monday as 1st weekday, etc.)

# After Windows is installed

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
