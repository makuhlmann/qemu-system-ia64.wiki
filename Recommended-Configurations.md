This page recommends specific hardware configurations for various operating systems.

**Note: You will need to specify NVRAM, ISO and hard-drive files yourself unless mentioned otherwise!**

**Note: This page is work in progress and will change over time!**

## NVRAM and ISO images

When you install an operating system, some configuration required for booting is written to NVRAM - a file that is placed in the QEMU directory by default. If you plan on running multiple different operating systems, it is recommended to specify separate NVRAM files via the -machine flag:

`-machine ia64-vpc,(other options),nvram=windows_xp.nvram`

When you want to attach a CD image for installation of an operating system, use the drive argument:

`-drive file=en_windows_xp_pro_64bit.iso,media=cdrom,format=raw,readonly=on`

## Using hard drive images

With qemu-img you can create a hard drive image to install an operating system to (or attach to an existing machine as a secondary drive):

`qemu-img create -f qcow2 windows_xp.img 16G`

To then use that image, use the -drive flag:

`-drive file=windows_xp.img,format=qcow2`

## Windows

### Windows XP (Version 2002)

Recommended configuration:

`qemu-system-ia64 -machine ia64-vpc,i8042=off,ahci=off -display gtk -m 1G -cpu merced -accel tcg,thread=multi -smp 2`

Notes:
- `i8042=off` disabled PS/2 mouse and keyboard - Windows XP works well with USB input, so this is not needed.
- `ahci=off` disables the AHCI (SATA) controller - Windows XP does not have drivers for it
- `-cpu merced` enables support for the Merced CPU which Windows XP was designed for (it does work on later CPUs but may be buggy)
- `-accel tcg,thread=multi -smp 2` enables 2 CPUs - the maximum Windows XP can support due to artificial licensing limitations

### Windows XP (Version 2003)

Recommended configuration:

`qemu-system-ia64 -machine ia64-vpc,i8042=off,ahci=off -display gtk -m 1G -accel tcg,thread=multi -smp 2`

Notes:
- `i8042=off` disabled PS/2 mouse and keyboard - Windows XP works well with USB input, so this is not needed.
- `ahci=off` disables the AHCI (SATA) controller - Windows XP does not have drivers for it
- `-accel tcg,thread=multi -smp 2` enables 2 CPUs - the maximum Windows XP can support due to artificial licensing limitations

### Windows Server 2003

Recommended configuration:

`qemu-system-ia64 -machine ia64-vpc,i8042=off,ahci=off -display gtk -m 1G -accel tcg,thread=multi -smp 4`

Notes:
- `i8042=off` disabled PS/2 mouse and keyboard - Windows Server 2003 works well with USB input, so this is not needed.
- `ahci=off` disables the AHCI (SATA) controller - Windows Server 2003 does not have drivers for it
- `-accel tcg,thread=multi -smp 4` enables 4 CPUs - up to 8 are supported by the emulator and Windows Server 2003

## Linux

### Debian 3.0

Download: https://cdimage.debian.org/mirror/cdimage/archive/3.0_r6/ia64/iso-dvd/debian-30r6-dvd-ia64-binary-1.iso

Recommended configuration:

`qemu-system-ia64 -machine ia64-vpc -display gtk -m 1G -nic model=i82557b -accel tcg,thread=multi -smp 4`

Notes:
- `-nic model=i82557b` enables the Intel i82557B Ethernet chipset which works more reliably with Debian
- `-accel tcg,thread=multi -smp 4` enables 4 CPUs - up to 8 are supported by the emulator
- Due to a bug in Debian 3.0, USB keyboards do not work, nor does it support absolute mouse inputs via a USB tablet - thus PS/2 is used for both by not disabling i8042

Installation notes:

- When installing Debian with XFree86 (GUI), make sure to choose the r128 driver, set the video memory to 16384 KB and select the PS/2 mouse input (`/dev/psaux`)
- To be able to log in to a desktop environment, you will need a non-privileged user that you create during setup. If you are stuck at the login screen and did not create another user, switch to a terminal with Ctrl+Alt+F1 (or `sendkey ctrl-alt-f1` using the QEMU monitor console), log in as root and create a new user.
- To update to the latest packages, add the following package sources to `/etc/apt/sources.list`:
```
deb http://archive.debian.org/debian/ woody contrib main non-free
deb http://archive.debian.org/debian-security/ woody/updates main contrib non-free
```