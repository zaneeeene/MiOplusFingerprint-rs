# Sufficient sepolicy overlay for MiOplusFingerprint-rs on POCO M4 Pro 5G

SELinux target: **vndk 31 / vendor sepolicy 31.0** (evergreen Android 12 vendor).
These are source `.te`/contexts files compiled with the device policy, so no
`_31_0` CIL suffix is required.

Target tree: `device/xiaomi/mt6833-common` + `device/xiaomi/everpal` (also
`evergo`/`evergreen` variants), built with
`device/mediatek/sepolicy_vndr` (vndk 31 vendor policy; AIDL fingerprint HAL
for an Android 13+ framework).

## Files to install

| File here | Destination in device tree |
|---|---|
| `hal_fingerprint_default.te` | `device/xiaomi/mt6833-common/sepolicy/vendor/hal_fingerprint_default.te` (replace existing file) |
| `service_contexts` | append contents to `device/xiaomi/mt6833-common/sepolicy/vendor/service_contexts` (create if absent) |
| `file_contexts.add` | append the `mfp-daemon` line to `device/xiaomi/mt6833-common/sepolicy/vendor/file_contexts` |
| `mfp-daemon.rc` | `device/xiaomi/mt6833-common/rootdir/etc/` or `.../vendor/etc/init/mfp-daemon.rc` |

The existing `device/xiaomi/mt6833-common/sepolicy/vendor/genfs_contexts`,
`file.te`, `hwservice.te` and `hwservice_contexts` can stay as they are:
- `genfs_contexts` already types the SPI5 fingerprint sysfs nodes as
  `vendor_sysfs_fingerprint`.
- MTK vendor policy (`device/mediatek/sepolicy_vndr/bsp/non_plat/file_contexts`)
  already labels `/dev/goodix_fp` as `fingerprint_device`, and
  `bsp/non_plat/hal_fingerprint_default.te` already grants `tee_device`,
  `teei_fp_device`, `teei_client_device`, `teei_control_file`, `uhid_device`,
  netlink socket and debugfs trace access.
- `property_contexts` already maps `persist.vendor.sys.fp.` to
  `vendor_fingerprint_prop`.

If you are not on the everpal/evergo/common tree and lack the original
`hal_fingerprint_default.te`, the replacement file includes those original
rules at the top.

## Required init changes

- Start `mfp-daemon` via `mfp-daemon.rc` as `system:system` + `input` group
  (matching the existing SPI5 sysfs ownership and `/dev/goodix_fp` mode 0666).
- **Disable the stock fingerprint service** so it does not share the SPI
  device: remove/disable `android.hardware.biometrics.fingerprint@2.3-service.xiaomi`
  and `vendor.fps_hal` (depending on which ROM tree you use).
- Keep `ro.hardware.fp.sideCap=true` in `vendor.prop`.
- Optional: remove the stock service binary/package and the HIDL
  `hwservice_contexts` entries after verifying mfp-daemon works.

## Notes on specific rules

- `vendor_xiaomi_fingerprint_service`, `vendor_oplus_panel_service`,
  `vendor_oplus_touch_service`: custom AIDL service types for the three extra
  services registered by `mfp-daemon` (the standard `IFingerprint/default`
  service type comes from platform policy). Plain `allow ... { add find }` is
  used instead of `add_service()` so a real Oplus panel/touch HAL, if present
  in a ColorOS port, is not blocked by a neverallow.
- `get_prop(..., vendor_default_prop)`: covers `ro.hardware.fp.sideCap`,
  `ro.hardware.fp.fod`, `ro.hardware.fp.fod.c` and
  `ro.hardware.fp.fod.touch.ctl.version`.
- `input_device`/`dmabuf_system_heap_device`/`sysfs_leds`: legacy FPC/Goodix
  HAL access, event devices, optional DMA buffers, and the backlight read in
  `OplusFingerprint::screen_state()`.
- `settings_service` + `vendor_executes_system_violators`: `arm()` invokes
  `/system/bin/settings get secure ...` on unlocked devices; `/system/bin/settings`
  is a shell script that executes `/system/bin/cmd settings`. The attribute is
  required because a vendor domain may not normally execute `system_file`.
  If you prefer not to grant this, gate `OplusFingerprint::arm()` with
  `if !self.daemon.fod().is_enabled() { return; }` — on the side-sensor LCD the
  FOD arm path is not needed.
- `sys.user.0.ce_available`: this is `exported3_system_prop`; vendor domains are
  neverallowed to read it on compatible-property builds. No allow is included;
  the resulting denial only means `user_unlocked()` returns false. Side-sensor
  authentication still works because `hal.authenticate()` runs regardless.

## Verify after boot

```bash
adb shell 'dmesg | grep -E "avc:.*(hal_fingerprint|mfp)"'
adb shell 'ls -Z /vendor/bin/hw/mfp-daemon /vendor/bin/hw/android.hardware.biometrics.fingerprint@2.3-service.xiaomi 2>/dev/null'
adb shell 'service list | grep -E "fingerprint|displaypanelfeature|IOplusTouch|IXiaomiFingerprint"'
adb shell 'getprop ro.hardware.fp.sideCap; getprop persist.vendor.sys.fp.vendor'
adb shell 'logcat -d -s mfp-daemon:* | grep -E "hal=open|fod=|sensor|daemon=ready"'
```

If any AVC denial remains, collect the exact `scontext`/`tcontext`/`tclass`
line and add only that permission. On a `userdebug` build you can test with
`adb shell setenforce 0` first to confirm the binary itself works, then switch
back to enforcing and add remaining rules.
