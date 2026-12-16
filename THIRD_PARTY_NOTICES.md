# Third-party notices

This repository contains a machine-specific OpenCore configuration and copies of third-party bootloader, firmware drivers, and kernel extensions. Their copyrights and licenses remain with their respective authors. No macOS installer or Apple system files are included.

- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg): `OpenCore.efi` and OpenCore UEFI drivers.
- [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [AppleALC](https://github.com/acidanthera/AppleALC), [WhateverGreen/RestrictEvents](https://github.com/acidanthera/RestrictEvents), [BrcmPatchRAM/BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM), and other kernel extensions retain their upstream licenses.
- [nullarc](https://github.com/luuumi-dev/nullarc): `PhxBringup.kext` is associated with this project. The binary in this EFI matches the TongFang reference EFI, rather than the local 0.4.0-alpha package. That package describes its PhxBringup source as MIT or GPL-2.0-only at the recipient's option; its MIT notice is in `LICENSES/nullarc-MIT.txt`. nullarc's separate system-side accelerator is **not** included.
- [TongFang 7840HS Hackintosh](https://github.com/kevin8717/TongFang-7840HS-Hackintosh): reference EFI configuration and ideas, under its MIT license. Its notice is in `LICENSES/TongFang-MIT.txt`.
- The remaining kext bundles, including MediaTek Wi-Fi/Bluetooth, VoodooI2C, VoodooPS2, VoodooHDA and USB-related drivers, retain their upstream licenses. See each project's own release and source repository before redistributing a modified binary.

No license is asserted here over third-party files. The `config.plist` in this repository has blanked personal SMBIOS fields; keep your own populated copy private.
