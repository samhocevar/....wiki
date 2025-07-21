# Install Windows

## Prerequisites

### BIOS/firmware configuration

 * Restore on AC Power Loss → *Power On*
 * Bootup Num-Lock → *Off*
 * Full Screen Logo → *Off*
 * Virtualization (VT-x or AMD-V) → *Enabled*

### Partitioning

Typical usage space for a developer Windows machine after 2 years of use:
- 50 GiB for `C:/Windows/`
- 60 GiB for `pagefile.sys` and `hyberfil.sys` (about 2× RAM amount)
- 35 GiB for `C:/Program Files/`
  - including 20 GiB for Visual Studio, and 5 GiB for MS Office
- 80 GiB for `C:/Program Files (x86)/`
  - including 40 GiB for Windows Kits, GDK, Xbox dev tools
  - including 20 GiB for PS5 dev tools (with 2 SDK versions installed)
  - including 10 GiB for PS4 dev tools (with 2 SDK versions installed)
- 10 GiB for `C:/ProgramData/`
- 30 GiB for Nintendo dev tools (with 2 SDK versions installed)
- 10 GiB for MSYS2

This is about 300 GiB in total; so at least 400 GiB is recommended for a Windows installation.

⚠️ this assumes that the following will be small or stored elsewhere:
- `C:/Users/` (user profiles), or at least the main user’s profile directory
- `C:/Program Files (x86)/Steam/`
- `C:/Program Files/Epic Games/`

⚠️ make sure to use UEFI and not legacy BIOS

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
