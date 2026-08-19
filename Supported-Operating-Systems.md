# Windows

| OS | Kernel | Supported | Notes | Build |
| --- | --- | --- | --- | --- |
| **Windows - Retail Releases** |
| Windows XP 64-bit Edition, Version 2002 | NT 5.1.2600 | ✅ Yes | - | - |
| Windows XP 64-bit Edition, Version 2003 | NT 5.2.3790 | ✅ Yes | - | - |
| Windows Server 2003 for 64-bit Itanium-based Systems | NT 5.2.3790 | ❗ Limited | SP1+ does not boot (see [#10](https://github.com/makuhlmann/qemu-system-ia64/issues/10)) | - |
| Windows Server 2008 for Itanium-Based Systems | NT 6.0.600x | ❓ Untested | - | - |
| Windows Server 2008 R2 for Itanium-Based Systems | NT 6.1.760x | ✅ Yes | - | - |
| **Windows - Beta Releases** |
| Windows Advanced Server Limited Edition, Version 1.0 | NT 5.1.2462 | ✅ Yes | | - |
| Windows Advanced Server Limited Edition, Version 1.1 | NT 5.1.3590 | ❓ Untested | - | - |
| Windows Advanced Server Limited Edition, Version 1.2 | NT 5.2.3663 | ❌ Broken | Does not boot (see [#11](https://github.com/makuhlmann/qemu-system-ia64/issues/11)) | - |
| Windows Longhorn Client Preview | NT 6.0.4051 | ❓ Untested | - | - |
| Windows Longhorn Client Preview 2 | NT 6.0.4074 | ❓ Untested | - | - |
| Windows Server 2008 Beta 2 | NT 6.0.5384.4 | ❓ Untested | - | - |
| Windows Server 2008 Beta 3 | NT 6.0.6001.16510 | ❓ Untested | - | - |
| Windows Server 2008 R2 Beta | NT 6.1.7000 | ❓ Untested | - | - |
| Windows Server 2008 R2 Release Candidate | NT 6.1.7100 | ❓ Untested | - | - |

## Recommended hardware

### All Windows versions:

- Disable the PS/2 controller for better mouse input via USB: `-machine ia64-vpc,i8042=off`

### Windows XP

- For the 2002 version, use a Merced CPU for best compatibility: `-cpu merced`
- For the 2003 version, use either a Merced or Madison CPU: `-cpu merced` or `- cpu madison`
- Windows XP can only use up to 2 CPUs due to artificial licensing limitations

### Windows Server 2003

- If you use RTM (no Service Pack), IA-32 execution is required. Use a Merced or Madison CPU: `-cpu merced` or `- cpu madison`

### Windows Server 2008

- To be tested

### Windows Server 2008 R2

- Use a Madison or Montecito CPU: `- cpu madison` or `-cpu montecito`
- The SCSI controller is not supported. Enable AHCI (`-machine ia64-vpc,i8042=off,ahci=on`) and set the interface of the HDDs and CDs to 'ide' by appending `,if=ide` to the `-drive` parameter value
- The default network controller is not supported. Use the 82545EM network adapter instead: `-nic model=e1000-82545em`