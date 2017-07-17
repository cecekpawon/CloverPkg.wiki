## Compiler build / installations:

Toolchain | Darwin | Windows
--- | --- | ---
`GCC49` / `GCC5` (cross-compiler) | Download & follow instruction from official Clover project [repository](https://sourceforge.net/p/cloverefiboot/code/HEAD/tree/): `buildgcc-4.9.sh` / `buildgcc-5.sh`, `buildgettext.sh`, `buildnasm.sh`. | Download & install ready to use `GCC` binaries up to `v5.2.0` from [here](https://sourceforge.net/projects/edk2developertoolsforwindows/files/Tool%20Chain%20Binaries/ia64/).
`XCODE5` | Download & install `Xcode Command Line Tools` from [here](https://developer.apple.com/download/).<br>Download & install `MTOC` from [here](https://gist.github.com/cecekpawon/76bf8fa3c6689f2ae48c82a21bb853a3). | -
`VS2015x86` | - | Download & install `Visual C++ 2015 Build Tools` from [here](http://landinghub.visualstudio.com/visual-cpp-build-tools).

## Script to compile:

Script | Darwin | Windows
--- | --- | ---
Name | `compile.sh` | `compile.cmd`

## Compiler flags:

To | Flags
:--- | :----
Embed FSInject / Aptiofix into Clover binary (BOOTX64.efi) |  -D EMBED_FSINJECT -D EMBED_APTIOFIX
Debug (advanced) | -D DEBUG_ALL / [ -D DEBUG_MAIN / -D DEBUG_LIB / -D DEBUG_SCREEN / -D DEBUG_SCAN_DRIVER / -D DEBUG_SCAN_LOADER / -D DEBUG_SCAN_TOOL / -D DEBUG_ACPI_PATCH / -D DEBUG_AML_GEN / -D DEBUG_ATI / -D DEBUG_BOOTER_PATCHER / -D DEBUG_CPU / -D DEBUG_DATAHUB / -D DEBUG_INJECT / -D DEBUG_EDID / -D DEBUG_FIX_DSDT / -D DEBUG_GMA / -D DEBUG_HIBERNATE / -D DEBUG_KERNEL_PATCHER / -D DEBUG_KEXT_INJECT / -D DEBUG_KEXT_PATCHER / -D DEBUG_MAC_ADDRESS / -D DEBUG_NVIDIA / -D DEBUG_NVRAM / -D DEBUG_PLATFORM_DRIVER / -D DEBUG_PLIST / -D DEBUG_SETTING / -D DEBUG_SMBIOS / -D DEBUG_SPD / -D DEBUG_STATE_GEN / -D DEBUG_VCARDLIST / -D DEBUG_IMG / -D DEBUG_ICNS / -D DEBUG_MENU / -D DEBUG_TEXT / -D DEBUG_COMMON / -D DEBUG_MEMLOG / -D DEBUG_FSINJECT / -D DEBUG_APTIOFIX / -D USB_SUPPORT ]
Workaround XCODE5 toolchain with XCODE 8 | -D NO_MSABI_VA_FUNCS
Alternative to set custom SIP to boot.efi flags instead of NVRAM | -D NO_NVRAM_SIP
Use plist lib to parse prelinked kexts xml | -D LAZY_PARSE_KEXT_PLIST
Force Darwin boot gray | -D BOOT_GRAY

### Darwin

```
$HOME                   (/Users/username/)
.
└── src
    ├── edk2
    │   ├── Build       (Compiled binaries)
    │   ├── CloverPkg   (CloverPkg sources)
    └── opt
        └── local       (Build tools)
```

```
cd src
git clone https://github.com/tianocore/edk2.git
cd edk2
git clone https://github.com/cecekpawon/CloverPkg.git
```

[[assets/compile-darwin.gif]]

### Windows

```
C:\                     (System drive)
├── cygwin
│   ├── bin
│   ├── dll
│   ├── include
│   ├── info
│   ├── lib
│   ├── share
│   └── x86_64-linux-gnu
└── Program Files (x86)
    ├── Microsoft Visual C++ Build Tools
    └── Microsoft Visual Studio 14.0
        ├── Common7
        └── VC
```

```
cd src
git clone https://github.com/tianocore/edk2.git
cd edk2
git clone https://github.com/cecekpawon/CloverPkg.git
cd BaseTools\Bin
git clone https://github.com/tianocore/edk2-BaseTools-win32 Win32
```

[[assets/compile-windows.gif]]
