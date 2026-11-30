# Device tree for the Samsung Galaxy Tab S6 Wi-Fi (gts6lwifi)

LineageOS 24.0 device configuration for the Samsung Galaxy Tab S6 Wi-Fi (SM-T860).
Requires `android_device_samsung_sm8150-common` (see Dependencies below).

| Basic                   | Spec Sheet                                         |
|------------------------:|:---------------------------------------------------|
| SoC                     | Qualcomm SM8150P Snapdragon 855                    |
| Display                 | 10.5" 2560x1600 Super AMOLED, S Pen                |
| Fingerprint             | Optical under-display (Egis ET713)                 |
| Cameras                 | 13 MP + 5 MP UW rear, 8 MP front                   |
| Launch Android version  | 9 (stock firmware: vendor 11, system 12)           |

## Status

Unofficial. Runs on one SM-T860 (stock firmware T860XXS5DWH1): installation, boot, Wi-Fi,
Google apps and the KernelSU-Next variant were checked; most other functions have not been
gone through on this model. The tree is a copy of `android_device_samsung_gts6l` (SM-T865,
the LTE model) with the blobs and model-specific values of the SM-T860 firmware T860XXU5DXJ1
and without the radio parts; see the status of that tree for what works there.

## Dependencies

`lineage.dependencies` lists `android_device_samsung_sm8150-common`
(`device/samsung/sm8150-common`), which in turn needs `android_hardware_samsung` from
LineageOS and the kernel `android_kernel_samsung_sm8150`. Neither the two device trees
nor the kernel are hosted on LineageOS's GitHub, so `roomservice` cannot resolve them by
name. The `local_manifests` repository published next to this one
contains the manifest (`gts6l.xml`) together with build and install instructions.

This tree is based on the official LineageOS trees listed in `NOTICE` and on the stock
Samsung firmware.
