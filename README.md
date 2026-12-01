# Lenovo G — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo G** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo G40-80** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-G-Hackintosh-EFI/releases/download/latest/Lenovo-G40-80-EFI.7z) · [Details](https://ocboot.com/lenovo-g40-80-efi/) |
| **Lenovo G480** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-G-Hackintosh-EFI/releases/download/latest/Lenovo-G480-EFI.7z) · [Details](https://ocboot.com/lenovo-g480-efi/) |
| **Lenovo G50-70m** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-G-Hackintosh-EFI/releases/download/latest/Lenovo-G50-70m-EFI.7z) · [Details](https://ocboot.com/lenovo-g50-70m-efi/) |
| **Lenovo G50-80** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-G-Hackintosh-EFI/releases/download/latest/Lenovo-G50-80-EFI.7z) · [Details](https://ocboot.com/lenovo-g50-80-efi/) |

## Model Notes & BIOS Settings

### Lenovo G40-80

Same as G40-80m.

### Lenovo G480

Wi-Fi card is not supported.

### Lenovo G50-70m

In BIOS under BOOT, set BOOT Mode to Legacy Support (`Leacay support`), otherwise graphical glitches will occur when booting into macOS.

Same as G50-70.

### Lenovo G50-80

Installed on an HDD; still fairly smooth thanks to the i7. Monterey 12.6.2 is the maximum supported version. The stock Qualcomm Wi-Fi card only works on older macOS versions and is unsupported on newer versions; Bluetooth does not work.

Wi-Fi unsupported, Bluetooth unsupported.

Graphical glitches on boot—close and reopen the lid to fix, or change resolution to 1600x900 to avoid glitches.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-G-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
