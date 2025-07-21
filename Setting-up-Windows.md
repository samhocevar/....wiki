### Partition disks

Typical usage space for a developer Windows machine (after 2 years of use):
- 50 GiB for `C:/Windows/`
- 35 GiB for `C:/Program Files/`
  - including 20 GiB for Visual Studio, and 5 GiB for MS Office
- 80 GiB for `C:/Program Files (x86)/`
  - including 40 GiB for Windows Kits, GDK, Xbox dev tools
  - including 20 GiB for PS5 dev tools (with 2 SDK versions installed)
  - including 10 GiB for PS4 dev tools (with 2 SDK versions installed)
- 40 GiB for `C:/ProgramData/`
  - including 30 GiB for the Visual Studio package cache, which can be disabled
- 30 GiB for Nintendo dev tools (with 2 SDK versions installed)
- 10 GiB for MSYS2
- ⚠️ this does not account for `C:/Program Files (x86)/Steam/` and `C:/Program Files/Epic Games/` which are _massive_ and should be installed somewhere else

This is less than 200 GiB in total; so 300 to 400 GiB seem pretty safe for a Windows installation, assuming the following is stored elsewhere:
- user profiles (`C:/Users/`)
- Steam and Epic Games installation directories

⚠️ make sure to use UEFI and not legacy BIOS

### Create installation media

From Windows:
- download Media Creation Tool from <https://www.microsoft.com/fr-fr/software-download/windows11>
- select United Kingdom English for the language (will have 24-hour clock by default, Monday as 1st weekday, etc.)

## Before installing anything

Change Visual Studio installer behaviour:
 - documentation at <https://learn.microsoft.com/en-us/visualstudio/install/configure-policies-for-enterprise-deployments>
 - disable package cache:
   - `reg add HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\VisualStudio\Setup /v KeepDownloadedPayloads /t REG_DWORD /d 0`
 - disable installer sounds:
   - `reg add HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\VisualStudio\Setup /v DisableSound /t REG_DWORD /d 1`

## Software installation

### 

# Misc

## General housekeeping

MSYS2 pacman cache cleanup:
 - install `pacman-contrib`
 - remove all cached packages except for the last version: `paccache -k1 -r`
 - remove all cached packages for uninstalled software: `paccache -k0 -u -r`