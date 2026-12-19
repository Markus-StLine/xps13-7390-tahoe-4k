# Hackintosh: Dell XPS 13 7390 on macOS Tahoe

> [!WARNING]
> **Experimental and untested.** This repository is for the XPS 13 7390 with the 4K panel (Sharp `SHP14AD`). The repository author does not own this model and has **never booted this configuration**. Try it from a USB stick only.

Based on [xps13-7390-tahoe](https://github.com/Markus-StLine/xps13-7390-tahoe). Differences from it, taken from [issue #2](https://github.com/Markus-StLine/xps13-7390-tahoe/issues/2) by @TTKTommy:
- Added `disable-agdc`, `framebuffer-flags` (`0x00835B0B`), and `framebuffer-patch-enable` to the iGPU in `DeviceProperties` (with `enable-backlight-registers-fix` normalized to `<data>AQAAAA==</data>` and ineffective `igfxrpsc=1` removed from `boot-args`).
- Added [`CFLVSwingFix.kext`](https://github.com/TTKTommy/CFLVSwingFix) to `Kernel > Add` to fix 4K 60 Hz (HBR2 5.40 Gbps) wake snow and intermittent black-flicker.
- Added the required 4K BIOS 1.21.0 DVMT variable notes and a Windows 11 pre-check script below.

The rest of this README (including *What works*, SMBIOS `MacBookPro16,4`, `itlwm`, `VoodooHDA`, and the release zip) still refers to the original FHD repository unless noted in [4K (UHD) panel and BIOS setup](#4k-uhd-panel-and-bios-setup).

macOS Tahoe 26.7.3 with OpenCore 1.0.8, upgraded from Sonoma 14.8.7, dual booting with Windows.

> Tested on a single machine. Back up first, and always try an EFI from a USB stick before touching the internal disk.

## Hardware

| Component | Model |
|---|---|
| Computer | Dell XPS 13 7390 |
| CPU | Intel Core i7-10510U (Comet Lake) |
| Graphics | Intel UHD Graphics 630 |
| RAM | 16 GB |
| SSD | Crucial P3 1 TB (CT1000P3SSD8) |
| Wi-Fi / Bluetooth | Intel AX200 |
| Audio | Realtek ALC299 |
| SMBIOS | MacBookPro16,4 |

## What works

| Feature | Status |
|---|---|
| Graphics acceleration (Metal 3) | ✅ |
| Wi-Fi | ✅ with `itlwm` + HeliPort |
| Bluetooth, including pairing | ✅ with the 2.5.4 fork (see below) |
| Audio (speakers) | ✅ with VoodooHDA |
| Brightness | ✅ slider, `Fn+S` / `Fn+B`; ❌ `Fn+↑` / `Fn+↓` (see below) |
| Sleep, from the menu and by closing the lid | ✅ Wi-Fi, Bluetooth and speaker audio come back after waking from the menu; the lid also wakes it, with `hibernatemode 0` (see *Power and sleep*) |
| Webcam, internal microphone | ✅ |
| USB: all three USB-C ports | ✅ a USB 3.2 stick is detected at 10 Gb/s on each |
| Headphone jack | ❔ not verified |
| Thunderbolt | ❔ not tested with a Thunderbolt device. The controller (Alpine Ridge) is detected and USB over the two left ports works, but System Information shows no Thunderbolt driver loaded. A USB-C hub (not Thunderbolt) was the only device tried |
| AirDrop | ❌ not supported by `itlwm` |
| Fingerprint reader, card reader | ❌ not configured |

## What is in this repository

The configuration and the ACPI tables. Prebuilt kexts, drivers and OpenCore binaries are not stored in the repository: either download them from their original projects (table below) or take the ready-made EFI attached to the [latest release](https://github.com/Markus-StLine/xps13-7390-tahoe/releases/latest). It leaves out `HfsPlus.efi` (proprietary, no clear license, entry disabled) and lists every component's license in the `NOTICE.md` included in the zip.

`config.plist` is the one in use, with three changes: serial numbers removed, entries for kexts not used on Tahoe deleted, and the `Misc > Tools` list emptied.

### Files to add

| File | Version | Source |
|---|---|---|
| `BOOTx64.efi`, `OpenCore.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi`, `ToggleSipEntry.efi` | 1.0.8 | [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases) |
| `HfsPlus.efi` | | [OcBinaryData](https://github.com/acidanthera/OcBinaryData) (see [HfsPlus.efi](#hfsplusefi)) |
| `Lilu.kext` | 1.7.2 | [Lilu](https://github.com/acidanthera/Lilu/releases) |
| `WhateverGreen.kext` | 1.7.1 | [WhateverGreen](https://github.com/acidanthera/WhateverGreen/releases) |
| `CFLVSwingFix.kext` | 1.0.0 | [CFLVSwingFix](https://github.com/TTKTommy/CFLVSwingFix) (MIT, source + build script; required for 4K 60 Hz eDP stability) |
| `VirtualSMC.kext`, `SMCProcessor.kext`, `SMCBatteryManager.kext`, `SMCDellSensors.kext` | 1.3.8 | [VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases) |
| `VoodooPS2Controller.kext` | 2.3.7 | [VoodooPS2](https://github.com/acidanthera/VoodooPS2/releases) |
| `VoodooI2C.kext`, `VoodooI2CHID.kext` | 2.9.1 | [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C/releases) |
| `BrightnessKeys.kext` | 1.0.3 | [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys/releases) |
| `CPUFriend.kext` | 1.3.0 | [CPUFriend](https://github.com/acidanthera/CPUFriend/releases) (`CPUFriendDataProvider.kext` is included here) |
| `NVMeFix.kext` | 1.1.1 | [NVMeFix](https://github.com/acidanthera/NVMeFix/releases) |
| `itlwm.kext` | 2.3.0 | [itlwm](https://github.com/OpenIntelWireless/itlwm/releases) |
| `IntelBluetoothFirmware.kext`, `IntelBTPatcher.kext` | 2.5.4 | [lshbluesky fork](https://github.com/lshbluesky/IntelBluetoothFirmware/releases) (unofficial) |
| `BlueToolFixup.kext` | 2.7.2 | [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases) |

### HfsPlus.efi

`HfsPlus.efi` is a proprietary Apple driver with no clear redistribution license, so it is not stored here and not in the release zip: download it yourself.

It lets OpenCore read HFS+ volumes, for example older installers and some Recovery media. The installed macOS (APFS) boots without it.

1. Download `HfsPlus.efi` from the `Drivers` folder of [OcBinaryData](https://github.com/acidanthera/OcBinaryData).
2. Copy it to `EFI/OC/Drivers/`.
3. In `config.plist`, under `UEFI > Drivers`, its entry must be enabled: it already is in this repository's `config.plist`, and **disabled** in the release zip.

If an entry is enabled but its file is missing, OpenCore stops at boot with an error. If you prefer not to use the driver, leave the file out and set the entry to disabled.

### Serial numbers

Generate your own with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) for `MacBookPro16,4` and replace these in `PlatformInfo > Generic`: `SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`.

## 4K (UHD) panel and BIOS setup

### 4K 60 Hz eDP signal-swing fix (`CFLVSwingFix.kext`)

On the 4K Sharp `SHP14AD` (`LQ133D1`, 3840×2160 @ 60 Hz, `533.25 MHz`, HBR2 5.40 Gbps × 4 lanes) panel, `AppleIntelCFLGraphicsFramebuffer` selects `HW strength setting=0x4` (`__ZL13gBTHWDPUValue[4]` = `0x0000201B / 0x0000009D`, 600 mV, 0 dB pre-emphasis, no `I_boost`). At 5.40 Gbps HBR2 this causes wake snow and random black-flicker in macOS (whereas 2.70 Gbps HBR / 4K30 and Windows 11 4K60 show 0 flicker).

[`CFLVSwingFix.kext`](https://github.com/TTKTommy/CFLVSwingFix) is a minimal MIT-licensed Lilu plugin that verifies a 24-byte signature around `__ZL13gBTHWDPUValue[3..5]` and patches index `[4]` in RAM to Intel's adjacent official `DDI_BUF_TRANS` entry `[5]`: `0x80005012 / 0x000000C0` (**600 mV, 3.5 dB pre-emphasis + `I_boost`**). Both entries can be verified in Intel's upstream Linux `i915` `_kbl_u_trans_dp` table ([`intel_ddi_buf_trans.c` L217–L228](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/i915/display/intel_ddi_buf_trans.c#L217-L228)) and [Intel's Open Source Graphics PRMs](https://www.intel.com/content/www/us/en/docs/graphics-for-linux/developer-reference/1-0/overview.html).

- **Verified on:** Dell XPS 13 7390 (i7-10710U, `SHP14AD` 4K60, BIOS `1.21.0`, OpenCore `1.0.8`, macOS `26.7.3`) — **0 wake snow and 0 flicker** across repeated `pmset displaysleepnow`, lid S3 sleep/wake, and normal desktop use.
- **Other 4K panel variants:** Not every 4K 7390 ships with `SHP14AD`. `CFLVSwingFix.kext` supports boot-args `cflvswing=0..6` (default `1`; `0` or `-cflvswingoff` disables the patch; `2..6` select other Intel PRM `DDI_BUF_TRANS` presets) without rebuilding the kext.
- **Caution (reviewed, not tested by the repository owner):**
  - Build `CFLVSwingFix.kext` from the [source](https://github.com/TTKTommy/CFLVSwingFix) rather than trusting the prebuilt zip, or at least try it from a USB stick first.
  - Presets `1`, `2`, `3` and `5` use entries of Intel's `_kbl_u_trans_dp` table. Presets `4` and `6` are custom values, not official entries.
  - The patch changes one entry of a shared table, so it may also affect external DisplayPort / USB-C outputs. That has not been tested.
- **Note:** Do not force `-igfxfcms` / `complete-modeset` on internal `FB0` (WhateverGreen intentionally excludes built-in eDP; forcing it causes repeated link-training failures and VBlank timeouts).

### Required BIOS settings (verified on BIOS 1.21.0)

**Standard BIOS Setup:**
- SATA Operation: `AHCI`
- Secure Boot / Intel PTT / Intel SGX / VT-d / Block Sleep: `Disabled / OFF`
- SpeedStep / C-States / Turbo Boost / Hyper-Threading / Intel Speed Shift (HWP) / Intel VT: `Enabled / ON`

**Hidden BIOS Setup variables (via `modGRUBShell.efi`):**

> [!CAUTION]
> The offsets below are verified specifically for **Dell BIOS 1.21.0**. Setup variable offsets can differ across BIOS versions — do not apply these blindly on another BIOS version without checking its IFR dump first.

| Command | Setting | Value | Notes |
|---|---|---|---|
| `setup_var SaSetup 0xF5 0x02` | DVMT Pre-Allocated | **64 MB** | **Required for 4K** (BIOS 1.21.0 max; 32 MB panics on 4K) |
| `setup_var SaSetup 0xF6 0x02` | DVMT Total Gfx Mem | **256 MB** | Keep factory default (`0x02`) |
| `setup_var CpuSetup 0x3E 0x00` | CFG Lock | **Disabled** | Required for `AppleXcpmCfgLock = false` |

### Optional: Windows 11 read-only pre-check

Before trying this EFI, you can run this read-only PowerShell snippet in Windows 11 (Administrator) to verify your exact model (`XPS 13 7390` vs `7390 2-in-1`), 4K panel EDID (`SHP14AD` or another panel), AHCI mode, Secure Boot, S3 sleep, and EFI partition size:

<details>
<summary>Show Windows 11 read-only pre-check PowerShell script</summary>

```powershell
$cs   = Get-CimInstance Win32_ComputerSystem
$bios = Get-CimInstance Win32_BIOS
$cpu  = Get-CimInstance Win32_Processor | Select-Object -First 1
Write-Host "Model      : $($cs.Manufacturer) $($cs.Model)"
Write-Host "BIOS       : $($bios.SMBIOSBIOSVersion)"
Write-Host "CPU        : $($cpu.Name.Trim()) (VT-x=$($cpu.VirtualizationFirmwareEnabled))"
try { Write-Host "SecureBoot : $(Confirm-SecureBootUEFI)" } catch { Write-Host "SecureBoot : Unknown" }
Get-CimInstance Win32_VideoController | ForEach-Object {
    Write-Host "GPU        : $($_.Name) | $($_.PNPDeviceID) | $($_.CurrentHorizontalResolution)x$($_.CurrentVerticalResolution)@$($_.CurrentRefreshRate)Hz"
}
Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorID | ForEach-Object {
    $mfg  = ($_.ManufacturerName | Where-Object { $_ -ne 0 } | ForEach-Object { [char]$_ }) -join ''
    $prod = ($_.ProductCodeID    | Where-Object { $_ -ne 0 } | ForEach-Object { [char]$_ }) -join ''
    Write-Host "Panel EDID : Mfg=$mfg Product=$prod ($($_.InstanceName))"
}
Get-CimInstance Win32_SCSIController | ForEach-Object { Write-Host "Storage    : $($_.Name) ($($_.DriverName))" }
Get-Partition | Where-Object { $_.GptType -eq '{c12a7328-f81f-11d2-ba4b-00a0c93ec93b}' } | ForEach-Object {
    Write-Host "EFI (ESP)  : Disk$($_.DiskNumber) Part$($_.PartitionNumber) $([math]::Round($_.Size/1MB,0)) MB"
}
(powercfg /a | Out-String).Trim().Split("`n") | Select-Object -First 6 | ForEach-Object { Write-Host $_.TrimEnd() }
```

To inspect the exact BIOS VBT (`$VBT`) eDP swing/pre-emphasis table for a non-`SHP14AD` panel, either extract `$VBT` from the Dell BIOS image with `UEFITool` or boot a Linux Live USB and run `intel_vbt_decode --file=/sys/kernel/debug/dri/0/i915_vbt`.

</details>

## Wi-Fi

Install [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) **before** upgrading. On Tahoe, open it, join your network and add it to your login items. This laptop has no Ethernet, and `itlwm` does not work in the installer or in Recovery.

## Bluetooth

Use `IntelBluetoothFirmware` and `IntelBTPatcher` **2.5.4** from the [lshbluesky fork](https://github.com/lshbluesky/IntelBluetoothFirmware/releases), with `BlueToolFixup`.

**Do not use the official `IntelBTPatcher.kext` 2.4.0.** On this machine it caused 7 identical kernel panics:

```
panic: IOGMD: not wired for the IODMACommand @IOMemoryDescriptor.cpp:3537
com.zxystd.IntelBTPatcher : CIntelBTPatcher::newHostDeviceRequest
Process: UVCAssistant
```

The patcher also intercepts the webcam's USB requests. The fork prepares the memory descriptor before reading it. No panic since switching, but the observation period is still short. See [IntelBluetoothFirmware#486](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/issues/486).

Disabling the patcher also stops the panics, but then new devices cannot be paired.

You also need the `-ibtcompatbeta` boot argument and these NVRAM variables (already in `config.plist`), without which `bluetoothd` keeps faulting:

| Variable | Value |
|---|---|
| `bluetoothInternalControllerInfo` | 14 zero bytes |
| `bluetoothExternalDongleFailed` | 1 zero byte |

## Brightness

Use only the classic backlight registers fix: `-igfxblr`, also set as the `enable-backlight-registers-fix` device property.

**Do not add `-igfxblt`**, even though WhateverGreen documents it for macOS 13.4 and later. On this machine, `-igfxblt -igfxbls` alone left the screen at minimum brightness, and with all three flags brightness could not be changed. The same failure of `-igfxblt` on recent macOS is reported in [bugtracker#2560](https://github.com/acidanthera/bugtracker/issues/2560). `-igfxbls` (smooth transitions) was removed too.

`Fn+S` lowers and `Fn+B` raises the brightness. The keys printed on the keyboard, `Fn+↓` and `Fn+↑`, do nothing yet.

## Audio

Tahoe no longer ships `AppleHDA`, so `AppleALC` is of no use. This setup uses [VoodooHDA 3.6.5](https://github.com/CloverHackyColor/VoodooHDA/releases/tag/Release365) installed in the system, following [this guide](https://github.com/vladII19/latitude-7390-tahoe-audio).

> **Security:** it needs `csr-active-config = 03040000`, which allows unapproved kernel extensions to load. `SecureBootModel` is also `Disabled`.

1. Reboot with the `config.plist` from this repository.
2. Unzip `VoodooHDA.kext`. In `Contents/Info.plist` set `VoodooHDAEnableVolumeChangeFix` to `true`, then, from the folder that contains the kext:

```bash
codesign --force --sign - VoodooHDA.kext
```

3. Install and load it:

```bash
sudo cp -RX VoodooHDA.kext /Library/Extensions/ && sudo chown -R root:wheel /Library/Extensions/VoodooHDA.kext && sudo chmod -R 755 /Library/Extensions/VoodooHDA.kext && sudo kmutil load -p /Library/Extensions/VoodooHDA.kext
```

4. Allow the extension in Privacy & Security and reboot.

It has to be reinstalled after every macOS update.

## Power and sleep

`config.plist` has `HibernateMode None`, so OpenCore cannot resume from a hibernation image. With the macOS defaults (`hibernatemode 3`, `standby 1`) a long sleep can end in a fresh boot and lose unsaved work. Turn hibernation off:

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0
```

The battery drains a little more during very long sleeps. The idle timers used on this laptop are a personal choice, not a requirement:

```bash
sudo pmset -c sleep 10 && sudo pmset -b sleep 5
```

`SMCBatteryManager` reports what the embedded controller says. The battery on this laptop is worn (about 58% of design capacity after 423 cycles); if yours is too, replacing it matters more than any setting.

## USB

No USB map: the main controller has 15 ports, within the macOS limit.

## Debugging

If boot hangs, add `-v debug=0x100 keepsyms=1` to the boot arguments.

## Credits

[Acidanthera](https://github.com/acidanthera), [OpenIntelWireless](https://github.com/OpenIntelWireless), [VoodooI2C](https://github.com/VoodooI2C), [CloverHackyColor](https://github.com/CloverHackyColor/VoodooHDA), [vladII19](https://github.com/vladII19/latitude-7390-tahoe-audio) and the [Dortania guide](https://dortania.github.io/OpenCore-Install-Guide/).

Made with help from Claude (Anthropic).

## License

[MIT](LICENSE) for the documentation and the configuration written for this repository. The ACPI tables in `EFI/OC/ACPI` come from the Sonoma EFI that was already on this laptop; their authors are unknown and the MIT license does not cover them.
