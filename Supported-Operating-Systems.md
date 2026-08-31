# Windows

| OS | Kernel | Supported | Notes | Build |
| --- | --- | --- | --- | --- |
| **Windows - Retail Releases** |
| Windows XP 64-bit Edition, Version 2002 | 5.1.2600 | ✅ Yes | - | r270 |
| Windows XP 64-bit Edition, Version 2003 | 5.2.3790 | ✅ Yes | - | r270 |
| Windows Server 2003 for 64-bit Itanium-based Systems | 5.2.3790 | ✅ Yes | - | r270 |
| Windows Server 2008 for Itanium-Based Systems | 6.0.600x | ✅ Yes | - | r270 |
| Windows Server 2008 R2 for Itanium-Based Systems | 6.1.760x | ✅ Yes | - | r270 |
| **Windows - Beta Releases** |
| Windows Advanced Server Limited Edition, Version 1.0 | 5.1.2462 | ✅ Yes | - | r270 |
| Windows Advanced Server Limited Edition, Version 1.1 | 5.1.3590 | ✅ Yes | - | r270 |
| Windows Advanced Server Limited Edition, Version 1.2 | 5.2.3663 | ✅ Yes | - | r383 |
| Windows Server 2003 Release Candidate 2 | 5.2.3718 | ❓ Untested | - | - |
| Windows XP 64-Bit Edition, Version 2003 - build 3787 | 5.2.3787 | ❓ Untested | - | - |
| Windows Server 2003 - build 3787 | 5.2.3787 | ❓ Untested | Installer boots | r383 |
| Windows Longhorn - build 4033 (idx01) | 6.0.4033 | ❓ Untested | Installer boots | r383 |
| Windows Longhorn Client Preview | 6.0.4051 | ✅ Yes | - | r383 |
| Windows Longhorn - build 4067 (idx01) | 6.0.4067 | ❓ Untested | - | - |
| Windows Longhorn Client Preview 2 | 6.0.4074 | ❓ Untested | - | - |
| Windows Server 2008 Beta 2 | 6.0.5384.4 | ❓ Untested | - | - |
| Windows Server 2008 Beta 3 | 6.0.6001.16510 | ❓ Untested | - | - |
| Windows Server 2008 R2 Beta | 6.1.7000 | ❓ Untested | - | - |
| Windows Server 2008 R2 Release Candidate | 6.1.7100 | ❓ Untested | - | - |

## Recommended hardware

### All Windows versions:

- Disable the PS/2 controller for better mouse input via USB: `-machine ia64-vpc,i8042=off`

### Windows XP

- For the 2002 version, use a Merced CPU for best compatibility: `-cpu merced`
- For the 2003 version, use either a Merced or Madison CPU: `-cpu merced` or `- cpu madison`
- Windows XP can only use up to 2 CPUs due to artificial licensing limitations

### Windows Server 2003

- If you use RTM (no Service Pack), a CPU with IA-32 execution (Merced or Madison) is recommended during the setup phase: `-cpu merced` or `- cpu madison`

### Windows Server 2008

- Use a Madison or Montecito CPU: `-cpu madison` or `-cpu montecito`
- The OS does not ship drivers for the default network controller. Use the PRO/1000 MT network adapter instead: `-nic model=e1000`

### Windows Server 2008 R2

- Use a Madison or Montecito CPU: `-cpu madison` or `-cpu montecito`
- The OS does not ship drivers for the default network controller. Use the 82545EM network adapter instead: `-nic model=e1000-82545em`
- The OS does not ship drivers for the SCSI controller. Enable AHCI instead (`-machine ia64-vpc,i8042=off,ahci=on`) and set the interface of the HDDs and CDs to 'ide' by appending `,if=ide` to the `-drive` parameter value

### Windows Advanced Server Limited Edition, Version 1.0

- Use a Merced CPU for best compatibility: `-cpu merced`
- Known issue: ATI Rage 128 PRO 2D hardware acceleration does not work with the included beta driver, Windows falls back to software rendering

### Windows Advanced Server Limited Edition, Version 1.1

- Known issue: publically available ISOs are not official and may not boot. When that happens, try running the setup loader manually via `fs0:\IA64\SETUPLDR.EFI` from the EFI shell to start the installation.

# Linux

| OS | Kernel | Supported | Notes | Build |
| --- | --- | --- | --- | --- |
| **Debian** |
| Debian 3.0 (Woody) | 2.4.18 | ✅ Yes | - | r270 |
| Debian 3.1 (Sarge) | 2.6.8 | ✅ Yes | - | r383 |
| Debian 4 (Etch) | 2.6.24 | ❓ Untested | - | - |
| Debian 5 (Lenny) | 2.6.26 | ❓ Untested | - | - |
| Debian 6 (Squeeze) | 2.6.32 | ❓ Untested | - | - |
| Debian 7 (Wheezy) | 3.2 | ❓ Untested | - | - |
| **Red Hat** |
| Red Hat Linux 7.x | 2.x.x | ❓ Untested | - | - |
| Red Hat Enterprise Linux 2.x | 2.4.9 | ❓ Untested | - | - |
| Red Hat Enterprise Linux 3 | 2.4.21 | ❓ Untested | - | - |
| Red Hat Enterprise Linux 4 | 2.6.9 | ❓ Untested | - | - |
| Red Hat Enterprise Linux 5 | 2.6.18 | ❓ Untested | - | - |
| **SUSE Linux** |
| SuSE Linux 7.2 | 2.x.x | ❓ Untested | - | - |
| SUSE Linux Enterprise 8 | 2.4.21 | ❓ Untested | - | - |
| SUSE Linux Enterprise 9 | 2.6.5 | ❓ Untested | - | - |
| SUSE Linux Enterprise 10 | 2.6.16 | ❓ Untested | - | - |
| SUSE Linux Enterprise 11 | 3.0 | ❓ Untested | - | - |
| **Ubuntu** |
| 5.10 Breezy Badger | 2.6.12 | ❓ Untested | - | - |
| 6.06 LTS Dapper Drake | 2.6.15 | ❓ Untested | - | - |
| 8.04 LTS Hardy Heron | 2.6.24 | ❓ Untested | - | - |
| 10.04 LTS Lucid Lynx | 2.6.32 | ❓ Untested | - | - |
| **Other** |
| Debian Testing ([2024-06 Snapshot](https://snapshot.debian.org/archive/debian-ports/20240608T194259Z/)) | - | ❓ Untested | ? | - |
| Gentoo (TBD) | ? | ❓ Untested | - | - |
| T2 SDE Linux | ? | ❓ Untested | - | - |

## Recommended hardware

### Debian 3.x (Woody & Sarge)

- Disable AGP to avoid graphical glitches when using a GUI: `-machine ia64-vpc,agp=off`
- Known issue: Debian 3.x may not boot (SCSI) or display graphics when using more than ~3.25 GB of RAM
- Known issue: Some games coming with Debian crash or display wrong colours. This is not an emulation bug, but a bug in the games.
- USB support and absolute input support is limited, make sure to keep PS/2 (i8042) enabled.
- When installing the Debian 3.0 X Server, use the r128 driver with the ATI Rage 128 PRO and mouse input via /dev/psaux

# Unix and others

| OS | Kernel | Supported | Notes | Build |
| --- | --- | --- | --- | --- |
| **HP-UX** |
| HP-UX 11i v1.5 (11.20) | - | ❓ Untested | - | - |
| HP-UX 11i v1.6 (11.22) | - | ❓ Untested | - | - |
| HP-UX 11i v2 (11.23) | - | ❓ Untested | - | - |
| HP-UX 11i v3 (11.31) | - | ❓ Untested | - | - |
| **FreeBSD** |
| FreeBSD 5.x | - | ❓ Untested | - | - |
| FreeBSD 6.x | - | ❓ Untested | - | - |
| FreeBSD 7.x | - | ❓ Untested | - | - |
| FreeBSD 8.x | - | ❓ Untested | - | - |
| FreeBSD 9.x | - | ❓ Untested | - | - |
| FreeBSD 10.x | - | ❓ Untested | - | - |
| **AIX** |
| AIX 5L Beta | - | ❓ Untested | - | - |
| **OpenVMS** |
| OpenVMS 8.x | - | ❓ Untested | - | - |

# Drivers

Certain components may require the installation of drivers to work in a certain OS. This is a (likely incomplete) list of known good drivers:

## NVIDIA Quadro2 Pro

The **experimental** NVIDIA Quadro2 Pro can be enabled via the `vga=nv15gl` flag as of release r383.

- NVIDIA Quadro2 Pro driver for Windows XP 64­‑bit edition (Version 2002)
    - Download: https://ftp.hp.com/pub/softlib/software1/wk202/wk202en/nvidia_wxp64_2220.exe
    - Version: 22.20
    - Release Date: October 11, 2001
    - Known issues: OpenGL 32-bit applications are not supported.  OpenGL applications must be compiled as 64-bit executables.

# Testing criteria

An OS is considered supported when it fulfils these criteria:
- The installation media boots without major workarounds
- The installation with default components (+ GUI if applicable) succeeds without major workarounds
- The installed OS boots without crashing
- The desktop (if present) can render at 800x600x24 minimum (depending on settings) using the ATI or Standard graphics
- The machine can connect to a network
- All included standard applications (including IA-32 and PA-RISC apps if present) run without errors or crashing

The OS must NOT:
- Run on every hardware combination available
- Be able to create EFI boot partitions on its own (on later HP hardware, this was for example done via Smart Setup or the EFI menu)