# Dell Precision 5570 — Complete macOS OpenCore Guide & EFI

An ~~actively maintained~~ OpenCore 1.0.8 EFI guide for running macOS Tahoe 26.7.2 on a Dell Precision 5570 with an Intel i7-12800H and Iris X<sup>e</sup> graphics.

---

## Screenshots & System Verification

| System Overview & Specs | Iris X<sup>e</sup> Metal 2 Graphics Acceleration (with an external display) |
| :---: | :---: |
| ![A screenshot of Hackintool showing the system overview](Screenshots/01_System_Overview.png) | ![A screenshot of macOS’ System Profiler showing the Intel Iris Xe GPU and the NVIDIA RTX A1000 GPU, with the latter having Metal 2 acceleration](Screenshots/02_GPU_Metal_Acceleration.png) |

| Peripherals & Storage | Full PCIe Device Tree |
| :---: | :---: |
| ![Peripherals Overview](Screenshots/03_Peripherals_Overview.png) | ![PCIe Tree](Screenshots/04_PCIe_Devices.png) |

---

## Hardware Specifications & Compatibility

| Component | Hardware Details | Status | Notes |
| :--- | :--- | :---: | :--- |
| **Model** | Dell Precision 5570 | `Supported` ||
| **Processor** | Intel Core i7-12800H | `Works` | `CpuTscSync` (`TSC_sync_margin=0 -cputsclock`); `CpuTopologyRebuild` disabled |
| **Integrated GPU** | Intel Iris X<sup>e</sup> Graphics GT2 (`8086:46A6`) | `Works` | 1536 MB VRAM, Metal 2, Full QE/CI via `WhateverXe v0.7.0` |
| **Dedicated GPU**  | NVIDIA RTX A1000 GPU (4 GB VRAM) [`10de-25b9`] | `Not Working` |  |
| **RAM** | 16 GB DDR5 4800 MHz (8 GB SODIMMs) | `Works` | Dual-Channel |
| **Storage** | 2 TB Samsung 970 EVO Plus NVMe SSD [`144d:a808`]| `Works` | Managed via `NVMeFix.kext v1.1.4` |
| **Display** | 15″ Full HD (1920x1200) 60Hz eDP Panel | `Works` | Native brightness slider, but brightness keys do not work |
| **External Displays** | Through the USB-C port with DP Alt Mode ([OpenUSB4](../../../../yuanshuai2017/OpenUSB4) doesn’t have support for external displays over Thunderbolt / USB4.) | `Works` | macOS doesn’t have MST, which is required for outputting to more than one display without them being mirrored.
| **Trackpad** | Precision Touchpad  | `Works` | Smooth cursor, clicks & gestures via `VoodooI2C v2.9.1` + `VoodooI2CHID` (`-vi2c-force-polling`) |
| **Keyboard** | PS/2 Keyboard | `Works` | `VoodooPS2Controller v2.3.8` |
| **Audio (Internal)** | Realtek ALC289 [`8086:51c8`] | `Works` | Sound from the internal speakers only outputs through the tweeters, not the subwoofers. With `alcid=33`, the sound outputs exclusively through the woofers (which sounds better than just the tweeters.)  |
| **Bluetooth** | Intel AX211 [`8086:51f0`] | `Works` | Scanning, pairing, mic input & A2DP audio with [BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM/), [IntelBTPatcher](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/), & [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/) |
| **Wi-Fi** | Intel AX211 [`8086:51f0`] | `Works` ||
| **Webcam** | Sonix webcam | `Works` |  |
| **USB Ports** | Two Thunderbolt 4 ports on the left side of the laptop [`8086:466e`, `8086:463f`] and a USB 3.2 Gen 2 port with DisplayPort Alt Mode on the right side [`8086:51ed`] | `Works` | USB works, and with [OpenUSB4](../../../../yuanshuai2017/OpenUSB4), hotplugging Thunderbolt devices works. |
| **Battery / Power** | | `Works` | Accurate readout & AC state via `SMCBatteryManager` |

---

## Post-Installation: Intel Iris X<sup>e</sup> Acceleration Restorer

After installing macOS (or if macOS ever starts up non-accelerated), run the automated script to install/rebuild `WhateverXe-Graphics-0.4.0` into `AuxiliaryKernelExtensions.kc`:

```bash
sudo ./Utilities/postinstall.sh
```
(*Or double-click [`Utilities/Restore_1536MB_Acceleration.command`](Utilities/Restore_1536MB_Acceleration.command) in the Finder.*)

### What `postinstall.sh` Automates
1. Purges any conflicting `/Library/Extensions` audio kexts (`HDAUniversal.kext`, `VoodooHDA.kext`, `AppleHDADisabler.kext`).
2. Clears macOS extension staging (`kmutil clear-staging`).
3. Locates or downloads `WhateverXe-Graphics-0.4.0.pkg` and validates `/Library/Extensions/AppleIntelTGL*` + `/Library/GPUBundles`.
4. Enforces `root:wheel` `755` permissions, clears quarantine attributes (`xattr -cr`), and disables `AllowOnePassMetalScaling` in `CoreMedia.plist`.
5. Builds `/Library/KernelCollections/AuxiliaryKernelExtensions.kc` via `kmutil create -n aux --allow-missing-kdk --no-authentication`.

> [!CAUTION]
> ### Ignore System Settings!
> When `activate_acceleration.sh` completes, macOS may show “System Extension Blocked.”
>
> 1. **DO NOT open System Settings → Privacy & Security!**
> 2. **DO NOT click “Allow” or “Restart” inside System Settings!**
>
> Clicking Restart inside System Settings runs macOS’ `kmutil rebuild` **without** `--allow-missing-kdk`, which will not let WhateverXe load, forcing the graphics to run in VESA mode.
>
> **Safe Reboot:** Press <kbd>Enter</kbd> directly in the Terminal script prompt → press **<kbd>Spacebar</kbd> → Reset NVRAM** once at the OpenCore picker → boot macOS normally[^1].

---

[^1]: This will wipe out any custom boot entries you have, so you may have issues booting other OSes.
## Installation & Setup Guide

### 1. BIOS Settings (<kbd>F2</kbd>)
* **Disable** Secure Boot (this may mess up Windows Hello if you are dual booting)

### 2. Generate Unique SMBIOS Before Booting (`MacBookPro16,2`)
> [!IMPORTANT]
> The [`EFI/OC/config.plist`](EFI/OC/config.plist) in this repository contains sanitized placeholder serial numbers (`C02000000000`). Generate your own unique SMBIOS values before signing into Apple ID / iCloud!

Use **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)** for **`MacBookPro16,2`** (see “[Generating an SMBIOS](../../wiki/Generating-an-SMBIOS)”) and update `PlatformInfo -> Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) in ProperTree.

### 3. Deploy to USB & Boot
1. Copy the [`EFI/`](EFI/) folder from this repository to the root of your FAT32 EFI partition (test on a USB drive first before touching your internal SSD!).
2. **Do not delete or overwrite `EFI/Microsoft` on your internal NVMe SSD** if you are dual-booting Windows.
3. Boot via <kbd>F12</kbd> → select USB → press **<kbd>Spacebar</kbd> → Reset NVRAM** on first boot → boot macOS.

---

## Post-Installation Utilities

Bundled in [`Utilities/`](Utilities/) (all Unix LF line endings):
* [`postinstall.sh`](Utilities/postinstall.sh) & [`Restore_1536MB_Acceleration.command`](Utilities/Restore_1536MB_Acceleration.command) — Installs/restores 1536 MB Iris X<sup>e</sup> Metal 2 `AuxKC` cleanly.
* [`optimize_power.sh`](Utilities/optimize_power.sh) — Configures `pmset` (disables hibernation/sleepimage to keep USB peripherals stable).

---

## Repository Structure

```text
precisiontosh-5570/
├── EFI/
│   ├── BOOT/
│   │   └── BOOTx64.efi
│   └── OC/
│       ├── ACPI/
│       │   ├── SSDT-EC.aml / .dsl
│       │   ├── SSDT-PLUG-ALT.aml / .dsl
│       │   ├── SSDT-PNLF.aml / .dsl
│       │   ├── SSDT-RTCAWAC.aml / .dsl
│       │   ├── SSDT-SBUS-MCHC.aml / .dsl
│       │   ├── SSDT-USBX.aml / .dsl
│       │   └── SSDT-XOSI.aml / .dsl
│       ├── Drivers/
│       │   ├── HfsPlus.efi
│       │   ├── OpenCanopy.efi
│       │   ├── OpenRuntime.efi
│       │   └── ResetNvramEntry.efi
│       ├── Kexts/
│       │   ├── AMFIPass.kext
│       │   ├── AppleALC.kext
│       │   ├── BlueToolFixup.kext
│       │   ├── BrightnessKeys.kext
│       │   ├── CpuTopologyRebuild.kext
│       │   ├── CpuTscSync.kext
│       │   ├── ForbiddenItlwm.kext
│       │   ├── IntelBTPatcher.kext
│       │   ├── IntelBluetoothFirmware.kext
│       │   ├── Lilu.kext
│       │   ├── NVMeFix.kext
│       │   ├── NullEthernet.kext
│       │   ├── RestrictEvents.kext
│       │   ├── SMCBatteryManager.kext
│       │   ├── SMCLightSensor.kext
│       │   ├── SMCProcessor.kext
│       │   ├── SimpleHDA.kext
│       │   ├── USBToolBox.kext
│       │   ├── UTBDefault.kext
│       │   ├── UTBMap.kext
│       │   ├── VirtualSMC.kext
│       │   ├── VoodooI2C.kext
│       │   ├── VoodooI2CHID.kext
│       │   ├── VoodooPS2Controller.kext
│       │   ├── WhateverXe.kext
│       │   └── XHCI-unsupported.kext
│       ├── Resources/
│       ├── OpenCore.efi
│       └── config.plist
├── Screenshots/
│   ├── 01_System_Overview.png
│   ├── 02_GPU_Metal_Acceleration.png
│   ├── 03_Peripherals_Overview.png
│   └── 04_PCIe_Devices.png
├── Utilities/
│   ├── activate_acceleration.sh # run this after setup!
│   ├── Restore_1536MB_Acceleration.command
│   ├── fix_tethering.sh
│   ├── optimize_power.sh
│   └── generate_smbios.md # make sure to read before booting into recovery for the first time
└── README.md
```

---

## Credits & Acknowledgements

* ### **[jigyanshu-codes](https://github.com/jigyanshu-codes/)** – The original EFI
* **[Acidanthera](https://github.com/acidanthera)** — OpenCorePkg, Lilu, VirtualSMC, AppleALC, BrcmPatchRAM (`BlueToolFixup`), NVMeFix, RestrictEvents, VoodooPS2, BrightnessKeys
* **[WhateverXe Team (`b00t0x`)](https://github.com/b00t0x/WhateverXe)** — Pioneering Intel Iris X<sup>e</sup> graphics acceleration on macOS
* **[laobamac](https://github.com/laobamac)** — `SimpleHDA` (`cn.laobamac.SimpleHDA`)
* **[Alexandred](https://github.com/alexandred)** & **[CoolStar](https://github.com/coolstar)** — `VoodooI2C` & `VoodooGPIO`
* **[DhinakG / USBToolBox](https://github.com/USBToolBox)** — `USBToolBox` & custom port mapping
* **[Dortania](https://dortania.github.io/)** — OpenCore Install & ACPI Guides
* **[Belugaa_01](https://www.reddit.com/user/Belugaa_01/)** — Initial Alder Lake-U WhateverXe offset discovery

---

Please feel free to leave a star if you found this helpful.
