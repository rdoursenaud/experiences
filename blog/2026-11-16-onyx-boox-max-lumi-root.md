---
abbreviations:  # Optional
    MAC: Media Access Control
#  <Term>: <Expanded Term>
date: '2026-11-16'
#downloads:  # Optional
#  - file: /files/<filename>
#    title: '<File name>'
#keywords:  # For search engines
#  - '<Keyword0>'
#  - '<Keyword1>'
short_title: 'Onyx Max Lumi'  # Optional. Max 40 chars
subject: 'Informatique • IT'
#subtitle: '<Sub title (article): Empty>'  # Max 500 chars
#tags:  # For humans
#  - '<Tag0>'
#  - '<Tag1>'
---
# Onyx Boox Max Lumi

:::{figure} /images/2026-11-16_max-lumi_onyx-boox.webp
:alt: Onyx Boox Max Lumi Hero Shot
:::

Version: `2023-12-12_20-35_3.5_4687b1901` (1,6 GB)

MAC: `00:2a:64:1c:c0:b7`

## Tech specs

> According to `CPU-Z` for Android, version `1.60` and `Device Info HW`, version `5.25.0`.

### SoC

**Qualcomm Snapdragon 636**

- Model: `Qualcomm Technologies, Inc.` `SDM636`
- Cores: `8`
- big.LITTLE: `HMP` (2 clusters)
- Architecture: `Kryo 260`
- Topology:
    - 4× `Qualcomm Kryo 280 LP` @ `1,61 GHz`
    - 4× `Qualcomm Kryo 280` @ `1,80 GHz`
- Revision: `r10p4`
- GPU: `Adreno 509`

### Device

- Model: `MaxLumi`
- Manufacturer: `ONYX`
- Board: `sdm606`
- Hardware: `qcom`
- Screen size: `13,33 inches`
- Screen resolution: `1650x2200`
- Screen density: `206 dpi`
- RAM: `4 GB` (`3744 MB`)
- Storage: `64 GB` (`49,54 GB` useable)  

- Touchscreen: `pt_i2c_adapter`
- Audio: `aw881xx_smartpa`
- Fingerprint: `sf_keys`
- Wi-Fi: `wcn3990`
- Sound: `sdm660sndcardk`
- RAM: `4 GB LPDDR4X`
- Flash: `UFS 2.1`
- Other unknown:
    - `unk09`
    - `unk1f`
    - `unk38`
    - `unk48`

### System

- Android Version: `10`
- API Level: `29`
- Security Patch Level: `2023-02-01`
- Bootloader: `unknown`
- Build ID: `2023-12-12_20-35_3.5_4687b1901`
- Java VM: `ART 2.1.0`
- OpenGL ES: `3.2`
- Kernel Architecture: `aarch64`
- Kernel Version: `4.4.194-perf-gc7a75cf-dirty (12698)`
- Root Access: `No`
- Google Play Services: `26.41.31 (100400-1002748488)`

### Battery

- Technology: `Li-Ion`
- Voltage: `4 150 mV`
- Capacity: `4 300 mAh`

## Resources

- https://www.mobileread.com/forums/showthread.php?s=f334bb56e293db44ab99a9e4ba7121f1&t=336523
- Similar for Note Max v4.2 (To fork maybe?): https://github.com/n0dal/inkroot

### Magisk

- https://github.com/topjohnwu/Magisk

### Firmware image

- https://downloads.boox.com/download/max (Older 3.2 only)

### Firmware endpoints

From: https://www.mobileread.com/forums/showpost.php?p=4398763&postcount=2

- Endpoint: http://data.onyx-international.cn/api/firmware/update?where=%7B%22buildNumber%22:0,%22buildType%22:%22user%22,%22deviceMAC%22:%22%22,%22lang%22:%22en_US%22,%22model%22:%22MaxLumi%22,%22submodel%22:%22%22,%22fingerprint%22:%22%22%7D  
  Decodes to `http://data.onyx-international.cn/api/firmware/update?where={"buildNumber":0,"buildType":"user","deviceMAC":"","lang":"en_US","model":"MaxLumi","submodel":"","fingerprint":""}`
- Download http://firmware-us-volc.boox.com/382647ca3866d28d1c3a519c8f1d62e6/update.upx

### Decrypt firmware image

- https://github.com/Hagb/decryptBooxUpdateUpx

```sh
python DeBooxUpx.py MaxLumi update.upx
```
Generates an unencrypted `update.zip` file.

### (Optional) Qualcomm Emergency Download

- https://github.com/bkerler/edl
- https://github.com/strongtz/edl-ng

#### Loader

`loader.elf`

- Identifying EDL (Firehose) loaders on XDA: https://xdaforums.com/t/identifying-edl-firehose-loaders.4525079/
- EDL Utility: https://www.temblast.com/edl.htm
- Qcomview: https://www.temblast.com/qcomview.htm

##### From Firehose

`prog_emmc_ufs_firehose_Sdm636_ddr.elf`?  
MD5: `206f007e7a247b5a4e64419aa4cb403a`

Source: https://github.com/OneLabsTools/Programmers/blob/master/prog_emmc_ufs_firehose_Sdm636_ddr.elf

## Explorations

### ADB

```sh
MaxLumi:/ $ getprop ro.boot.verifiedbootstate
orange
MaxLumi:/ $ getprop ro.boot.flash.locked
0
MaxLumi:/ $ getprop ro.boot.vbmeta.device_state
(empty)
MaxLumi:/ $ getprop ro.boot.veritymode
enforcing
MaxLumi:/ $ getprop ro.boot.slot_suffix
(empty)
```

### Fastboot

```sh
adb reboot bootloader
fastboot devices -l
2A1B42B8               fastboot usb:1-1
fastboot reboot
```

## Magisk patch

1. Download latest release. Mine is `Magisk-v31.1.apk`.

2. Install: `adb install Magisk-v31.1.apk`

3. Set storage permissions to allowed for Magisk.

4. Push `boot.img`:

```sh
adb push boot.img /sdcard/Download/
```

5. Execute Install from Magisk App on the device.

6. Pull patched image:

```sh
adb pull /sdcard/Download/magisk_patched-31100_NjZud.img ./
```

### Test / Temporary root

```sh
fastboot boot magisk_patched-31100_NjZud.img
```

### Permissions

Enable `root` for `adb shell`:  
Magisk -> Super-utilisateur -> + -> Shell (com.android.shell) -> Tick

```sh
adb shell
su
```

### Install / Permanent root

```sh
adb reboot bootloader
fastboot flash boot magisk_patched-31100_NjZud.img
fastboot reboot
```

## (Optional) Low level Recovery/Dump/Root

% May need a deep-flash cable `Qualcomm deep flash cable` or `EDL cable` if bricked

```sh
adb reboot edl
edl --loader=prog_emmc_ufs_firehose_Sdm636_ddr.elf r boot boot.img
edl --loader=prog_emmc_ufs_firehose_Sdm636_ddr.elf r vbmeta vbmeta.img
# TODO: GPT + full
# TODO: Compare boot.img to boot.img extracted from OTA
# TODO: Patch with magisk (KEEPVERITY=true KEEPFORCEENCRYPT=true)
edl --loader=prog_emmc_ufs_firehose_Sdm636_ddr.elf w boot patched-boot.img
edl --loader=prog_emmc_ufs_firehose_Sdm636_ddr.elf reset
```
