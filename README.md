# Dolby Audio Moto G6 Magisk Module

## DISCLAIMER
- Dolby apps and blobs are owned by Dolby™.
- The MIT license specified here is for the Magisk Module only, not for Dolby apps and blobs.

## Description
- Equalizer global type sound effect ported from Motorola Moto G6 (ali) and integrated as a Magisk Module for all supported and rooted devices with Magisk
- Conflicted with `vendor.dolby.hardware.dms@2.0-service`

## Sources
- https://dumps.tadiphone.dev/dumps/motorola/ali user-9-PPS29.118-11-aa435-release-keys
- libsqlite.so: https://dumps.tadiphone.dev/dumps/zte/p855a01 msmnile-user-11-RKQ1.201221.002-20211215.223102-release-keys
- DaxUI.apk: https://apkcombo.com/id/dolby-atmos/com.dolby.dax2appUI/download/apk
- system_black: https://t.me/viperatmos DolbyAtmos-moto-onepower-0.01-ACDB.zip modified by @aipx
- Dolby codecs files: https://dumps.tadiphone.dev/dumps/motorola/sofiap_sprout sofiap_ao_eea-user-10-QPRS30.80-109-2-6-6e7cd-release-keys
- libhidlbase.so, libhidltransport.so, & libhwbinder.so: CrDroid ROM Android 13
- libutils.so: LineageOS 23 Android 16 BP2A.250605.031.A2 1758630651
- libmagiskpolicy.so: Magisk (debug) 31.0 (31000)

## Screenshots
https://t.me/androidryukimodsdiscussions/610

## Requirements
- armeabi-v7a or arm64-v8a with armeabi-v7a support architecture
- 32 bit HIDL audio service
- Android 8 (SDK 26) and up
- Magisk or Kitsune Mask or KernelSU or Apatch installed (Recommended to use Magisk Delta/Kitsune Mask for systemless early init mount manifest.xml if your ROM is Read-Only https://t.me/ryukinotes/49)

## Download Links and Changelog

v1.0.0 https://github.com/reiryuki/Dolby-Audio-Moto-G6-Magisk-Module
- Add a new optional dolby.bass_freq to change bass-enhancer-cutoff-frequency values. Please read Optionals below.
- Fix sepolicy denials in Android 17

v9.9 https://move2link.co/62a26bf
- Update libmagiskpolicy.so from Magisk (debug) 31.0 (31000)
- Prepare /storage/emulated/"$UID"/Android/data/$PKG/ directories
- Add a new optional dolby.mod_xml to let users to use any modified/custom dax-default.xml. Please read Optionals below.

v9.8 https://move2link.co/67461a0
- Revert system service mode and using back vendor service instead

v9.7
- Fix manifest.xml detection bug in some ROMs
- Fix sepolicy denial

v9.6
- Check functions in mirror /apex files instead of mirror /system if exist
- Remove hardware services conflict restart (Use this instead: https://github.com/reiryuki/Hardware-Services-Restarter-Magisk-Module)
- Fix sepolicy denial

v9.5
- Fix inaccessible libhwbinder.so in some ROMs

v9.4
- Support NoMount metamodule
- Resets module folders/files permissions at post-fs-data
- Move _uninstall.log to /data/adb/logs/
- Hides in-bulit LunarisDolby.apk
- Removes conflicted weird modules

v9.3
- Update libmagiskpolicy.so from Magisk (stable) 30.7 (30700) (fixes sepolicy denials in KernelSU)
- Does not disable raw playback (You can use Audio Compatibility Patch Reborn Magisk Module instead)

v9.2
- Fix wrong target in latest KernelSU
- Improve detections

v9.1
- Fix wrong manifest.xml location patch target in latest Magisk version

## Download Tutorial
https://t.me/ryukinotes/97

## WARNING!!!
Possibility of bootloop or even softbrick or a service failure on Read-Only ROM if you don't use Magisk Delta/Kitsune Mask.

## Installation Guide
- Recommended to use Magisk Delta/Kitsune Mask https://t.me/ryukinotes/49
- Remove any other else Dolby MAGISK MODULE with different name (no need to remove if it's the same name)
- Reboot
- If you are using KernelSU, you need to disable Unmount Modules by Default in KernelSU app settings and install https://github.com/KernelSU-Modules-Repo/meta-overlayfs or https://github.com/KernelSU-Modules-Repo/magic_mount_rs or https://github.com/KernelSU-Modules-Repo/hybrid_mount or https://github.com/maxsteeel/nomount first depending on ROM compatibility
- If you have Dolby in-built in your ROM, then you need to activate data.cleanup=1 at the first time install (READ Optionals below!)
- Install this module via Magisk app or Kitsune Mask app or KernelSU app or Apatch app or Recovery if Magisk or Kitsune Mask installed
- Install AML Magisk Module https://t.me/ryukinotes/34 only if using any other else audio mod module
- Reboot
- If you are using KernelSU, you need to allow superuser list manually all package name listed in package.txt (and your home launcher app also) (enable show system apps) and reboot afterwards
- If you are using SUList, you need to allow list manually your home launcher app (enable show system apps) and reboot afterwards
- If you have vibrator, camera, charging/USB, SIM card/RIL, display, brightness, WiFi, thermal, and sensors issues (fingerprint, proximity, gyroscope, etc.), then install https://github.com/reiryuki/Hardware-Services-Restarter-Magisk-Module also

## Optionals
- https://t.me/ryukinotes/8
- https://t.me/ryukinotes/101
- Global: https://t.me/ryukinotes/35
- Stream: https://t.me/ryukinotes/52

## Troubleshootings
- https://t.me/ryukinotes/10
- https://t.me/ryukinotes/11
- Global: https://t.me/ryukinotes/34

## Support and Bug Report
- https://t.me/ryukinotes/54
- If you don't do above, issues will be closed immediately

## Credits and Contributors
- @HuskyDG
- @HELLBOY017
- @aipx
- https://t.me/viperatmos
- https://t.me/androidryukimodsdiscussions
- https://t.me/androidappsportdevelopment

## Sponsors and Donation
https://t.me/ryukinotes/25


