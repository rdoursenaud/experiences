---
abbreviations:  # Optional
  <Term>: <Expanded Term>
date: '<YYYY-MM-DD>'
downloads:  # Optional
  - file: /files/<filename>
    title: '<File name>'
keywords:  # For search engines
  - '<Keyword0>'
  - '<Keyword1>'
short_title: '<Short title (menus): Template>'  # Optional. Max 40 chars
subject: '<FR> • <EN>'  # Max 40 chars
# One of:
# subject: 'Électronique • Electronics'
# subject: 'Engagement • Advocacy'
# subject: 'Impression • Printing'
# subject: 'Inclassable • Unclassifiable'
# subject: 'Informatique • IT'
# subject: 'Juridique • Legal'
# subject: 'Musique • Music'
# subject: 'Techno. Audio • Audio Tech.'
# subject: 'Techno. Éclairage • Lighting Tech.'
# subject: 'Techno. Internet • Internet Tech.'
# subject: 'Techno. Musique • Music Tech.'
# subject: 'Techno. Réseau • Networking Tech.'
# subject: 'Techno. Vidéo • Video Tech.'
subtitle: '<Sub title (article): Empty>'  # Max 500 chars
tags:  # For humans
  - '<Tag0>'
  - '<Tag1>'
#title: '<Long title (article): An awesome blog entry template>'  # Optional: prefer using an H1 heading
---
# <An awesome blog entry template>

## Kernel

```sh
adb shell uname -a
Linux localhost 4.4.194-perf-gc7a75cf-dirty #243 SMP PREEMPT Thu Nov 30 16:57:50 CST 2023 aarch64
```

## Partitions

```sh
adb shell su -c 'ls -l /dev/block/by-name'|wl-copy
total 0
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 abl -> /dev/block/sde8
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 apdp -> /dev/block/sde23
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 bluetooth -> /dev/block/sde6
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 boot -> /dev/block/sde12
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 cache -> /dev/block/sda7
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 cdt -> /dev/block/sdd1
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 cmnlib -> /dev/block/sde13
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 cmnlib64 -> /dev/block/sde14
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 ddr -> /dev/block/sdd2
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 devcfg -> /dev/block/sde15
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 devinfo -> /dev/block/sde22
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 dip -> /dev/block/sde21
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 dpo -> /dev/block/sde25
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 dsp -> /dev/block/sde7
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 frp -> /dev/block/sda5
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 fsc -> /dev/block/sdf3
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 fsg -> /dev/block/sde19
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 hyp -> /dev/block/sde3
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 keymaster -> /dev/block/sde9
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 keystore -> /dev/block/sda4
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 limits -> /dev/block/sde27
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 logdump -> /dev/block/sda8
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 logfs -> /dev/block/sde29
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 mdtp -> /dev/block/sde11
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 mdtpsecapp -> /dev/block/sde10
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 misc -> /dev/block/sda3
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 modem -> /dev/block/sde5
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 modemst1 -> /dev/block/sdf1
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 modemst2 -> /dev/block/sdf2
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 msadp -> /dev/block/sde24
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 onyxconfig -> /dev/block/sda9
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 persist -> /dev/block/sda2
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 pmic -> /dev/block/sde4
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 rawdump -> /dev/block/sde32
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 recovery -> /dev/block/sde18
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 rpm -> /dev/block/sde1
lrwxrwxrwx 1 root root 14 1973-02-10 21:13 sda -> /dev/block/sda
lrwxrwxrwx 1 root root 14 1973-02-10 21:13 sdb -> /dev/block/sdb
lrwxrwxrwx 1 root root 14 1973-02-10 21:13 sdc -> /dev/block/sdc
lrwxrwxrwx 1 root root 14 1973-02-10 21:13 sdd -> /dev/block/sdd
lrwxrwxrwx 1 root root 14 1973-02-10 21:13 sde -> /dev/block/sde
lrwxrwxrwx 1 root root 14 1973-02-10 21:13 sdf -> /dev/block/sdf
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 sec -> /dev/block/sde20
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 splash -> /dev/block/sde26
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 ssd -> /dev/block/sda1
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 sti -> /dev/block/sde30
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 storsec -> /dev/block/sde31
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 system -> /dev/block/sda6
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 toolsfv -> /dev/block/sde28
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 tz -> /dev/block/sde2
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 userdata -> /dev/block/sda10
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 vbmeta -> /dev/block/sde16
lrwxrwxrwx 1 root root 16 1973-02-10 21:13 vendor -> /dev/block/sde17
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 xbl -> /dev/block/sdb1
lrwxrwxrwx 1 root root 15 1973-02-10 21:13 xblbak -> /dev/block/sdc1
```


## HDMI

Toshiba TC358840

HDMI->MIPI CSI-2

Contrôle sur i2c.

HDMI(PC) → TC358840 (HDMI→CSI-2, dual-link, ≤2048px/liens)   ← entrée, pas dans sysfs
         → ISP Qualcomm (CSID/IFE) → HAL caméra "i2c_camera"
         → app monitor → EPDC (epdc_ioctl)
         → TC358762 (CSI-2→DSI)                                ← sortie, dans sysfs
         → max17135 + dalle e-ink


## I2C
```sh
cat /sys/bus/i2c/devices/*/name
i2c_camera
pt_i2c_adapter
aw881xx_smartpa_l
aw881xx_smartpa_r
wacom_i2c
lm3630a ?
tc358762 -> DPI to DP
max17135 -> ePaper driver
MSM-I2C-v2-adapter
MSM-I2C-v2-adapter
MSM-I2C-v2-adapter
MSM-I2C-v2-adapter
```

https://github.com/facebookincubator/Portal-Kernel/blob/master/drivers/media/i2c/tc358840.c
