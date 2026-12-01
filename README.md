# ASUS ROG AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS ROG AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS ROG Strix G15 G513 G17 G713** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-AMD-Hackintosh-EFI/releases/download/latest/ASUS-ROG-Strix-G15-G513-G17-G713-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-g15-g513-g17-g713-efi/) |
| **ASUS ROG Strix SCAR 15 G533QS** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-AMD-Hackintosh-EFI/releases/download/latest/ASUS-ROG-Strix-SCAR-15-G533QS-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-scar-15-g533qs-efi/) |
| **ASUS ROG Zephyrus 13 Flow X13** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-AMD-Hackintosh-EFI/releases/download/latest/ASUS-ROG-Zephyrus-13-Flow-X13-EFI.7z) · [Details](https://ocboot.com/asus-rog-flow-x13-gv301qc-efi/) |
| **ASUS ROG Zephyrus G14 G15** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-AMD-Hackintosh-EFI/releases/download/latest/ASUS-ROG-Zephyrus-G14-G15-EFI.7z) · [Details](https://ocboot.com/asus-rog-zephyrus-g14-g15-efi/) |

## Model Notes & BIOS Settings

### ASUS ROG Strix G15 G513 G17 G713

The dGPU is an AMD 6800M, which would normally work on Hackintosh, but this laptop cannot switch to dGPU-only mode in BIOS. The built-in display is wired to the iGPU while external displays are wired to the AMD 6800M; because the AMD iGPU driver cannot be enabled alongside WhateverGreen (WEG), the dGPU had to be disabled, so external displays do not work.

The iGPU driver still does not support hardware acceleration, so hardware acceleration must be turned off in browsers like Chrome for smooth playback/scrolling.

Microphone works with slight static noise; AppleALC layout-id 13 or 21 both work.

MT7921 Wi-Fi works, but Bluetooth does not.

Compatible models: ROG Strix G17 G713 / G15 G513.

### ASUS ROG Strix SCAR 15 G533QS

ASUS ROG Strix Scar 15 Plus (Strix Scar 15 G533QS, AMD Cezanne platform, R7-5800H + RTX 3080) Hackintosh, Ventura 13.7.1.

### ASUS ROG Zephyrus 13 Flow X13

ASUS ROG Flow X13 (AMD Cezanne platform, R9-5900HS) Hackintosh.

Known Issues:
- External display untested;
- Built-in microphone does not work (a headset mic can be used);
- AMD iGPU has no hardware acceleration for video encoding/decoding under macOS.

### ASUS ROG Zephyrus G14 G15

ASUS ROG Zephyrus G15 (GA502IV, AMD Renoir platform, R7-4800HS) Hackintosh.

Audio, trackpad, battery, Wi-Fi, Bluetooth, and external display all work and run stably. The AMD iGPU lacks hardware acceleration, which is fine for general work and entertainment.

Note one unpredictable isolated case: the stock display panel exhibited full-screen artifacts/glitches (while an external DP monitor worked normally), which was resolved only after replacing the panel. Unclear if this is an isolated issue—keep an eye out for screen glitches after installation.

ASUS ROG Zephyrus G15 (GA503QR, AMD Cezanne platform, R9-5900HS) Hackintosh.

ASUS ROG Zephyrus G14 (AMD Renoir platform) Hackintosh, Ventura 13.6.5 (early 2024).

This model has no Ethernet port, only wireless. Regarding the SSD: unsure what the stock SSD is since the drive was swapped for this install; if yours is a Samsung/Micron SSD or similar, check Hackintosh compatibility.

Disable Secure Boot in BIOS; no other modifications are required, though make sure SATA/storage mode is set to AHCI.

Unsure what the stock SSD is as the drive was replaced for this install; if it is a Samsung SSD or similar, check whether it is supported for Hackintosh.

Universal compatibility: Zephyrus G14 GA401IV, Zephyrus G15 GA502, GA503.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-ROG-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
