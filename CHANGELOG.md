# Changelog — POCO M4 Pro 5G (evergreen / evergo) adaptation

## Credits

- **Original project:** [hoshikv/MiOplusFingerprint-rs](https://github.com/hoshikv/MiOplusFingerprint-rs) by **hoshikv** — Rust AIDL fingerprint HAL with Oplus/ColorOS bridge, based on [hoshikv/mfp-daemon-rs](https://github.com/hoshikv/mfp-daemon-rs) and Xiaomi's legacy fingerprint HAL integration.
- **License:** MIT (upstream `LICENSE` retained).
- **Device references:** [Xiaomi-MT6833/kernel_xiaomi_evergo](https://github.com/Xiaomi-MT6833/kernel_xiaomi_evergo) (`drivers/input/fingerprint/{fpc1542,goodix}`) and [Xiaomi-MT6833/device_xiaomi_everpal](https://github.com/Xiaomi-MT6833/device_xiaomi_everpal) (`ro.hardware.fp.sideCap=true`).

## Changes for evergreen / evergo

- Side-mounted FPC1542/Goodix sensor support: `FodEngine::start()` additionally refuses to enable the UDFPS/HBM stack when sensor type is `POWER_BUTTON` (4), so `/dev/mi_display/disp_feature`, HBM ioctls, `fod_press_status`, touch evdev and TouchFeature modes 10/35/41 are never armed on evergreen.
- `getSensorProps()` reports `POWER_BUTTON`, empty `sensorLocations`, and `halHandlesDisplayTouches=false` for side sensors.
- `OplusFingerprint` gating: TouchFeature calls, backlight/refresh-rate restore and AOD/doze hooks are skipped on side sensors; the panel stub reports UDFPS type `0` and ignores AOD hooks.
- `main()` only starts the AOD/pickup helper when FOD is enabled.
- Legacy HAL direct-open now also probes `fingerprint.<vendor>.default.so` and `fingerprint.<vendor>.mt6833.so`, matching the evergreen vendor blobs (`fpc`, `goodix`).
- The everpal/MT6833 sepolicy overlay targets vendor sepolicy 31.0 (vndk 31); source `.te` rules are version-agnostic.
- Added the everpal/MT6833 sepolicy overlay under `sepolicy/` (`hal_fingerprint_default.te` replacement, vendor `service_contexts` entries, `mfp-daemon` file context, init rc and notes).
- Build-tested with `cargo check` on an `aarch64-linux-android` host; on-device testing is still required.
