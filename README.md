# Fire TV Cube 3 Kodi DV FEL

**Dolby Vision profile 7 FEL in stock Kodi 22 RC2 (`org.xbmc.kodi`) on Fire TV Cube 3rd Gen (`gazelle`, Android 9 / FireOS 7) and Codec2 Amlogic boxes.** This is a Magisk module with a Zygisk library. It loads only into `org.xbmc.kodi` and makes Kodi's MediaCodec Surface pipeline feed the Dolby Vision enhancement layer through `libdvfelplay.so` and `dvfel.ko`, so UHD Blu-ray FEL remuxes play with the base layer and enhancement layer composed.

No LSPosed is needed, and nothing in Kodi's APK is changed (`org.xbmc.kodi.fel` is intentionally left untouched because it already includes built-in `CAndroidFEL`). Turn the module off or remove it and Kodi is stock again.

Adapted from [kushmint](https://www.reddit.com/user/kushmint/)'s `onn_stremio_fel` and the Cube 3 Stremio module (`cube3_stremio_fel`), using the Fire TV Cube 3 `dvfel.ko` kernel interface and `libdvfelplay` work from [signde/firetv-passthrough](https://github.com/signde/firetv-passthrough) (and [signde/xbmc](https://github.com/signde/xbmc)), adding Kodi's unset-profile (`profile == -1`) HEVC DV probing path alongside OpenMAX (`OMX.amlogic.*`) and Codec2 (`c2.amlogic.*`) support, Android 9 `native_setup` 3-arg ABI probing, `video/hevc` P7/P8 fallback upgrade with rollback protection, and `code_cache` library loading fallback for FireOS SELinux policies.

## What you need

| | |
|---|---|
| **Box** | Fire TV Cube 3rd Gen (`gazelle`, Android 9 API 28, FireOS 7) rooted with Magisk, **Zygisk on** (also supports Android 10+ `c2.amlogic.*` devices) |
| **Kernel module** | `dvfel.ko` active on `/dev/dvfel` (Tesseract VP / `firetv_passthrough` or `onn_dvfel`) |
| **App** | Stock Kodi 22 RC2 (`org.xbmc.kodi`, `armeabi-v7a`) |

## Required Kodi settings

Configure these in Kodi (**Settings → Player → Videos**, Expert mode):

- **Dolby Vision compatibility mode**: **OFF** (required so Kodi opens `video/dolby-vision` natively with `"profile"` omitted rather than forcing Profile 8 conversion in Kodi)
- **Allowed HDR formats**: includes **Dolby Vision**
- **Allow hardware acceleration - MediaCodec (Surface)**: **ON**

## Install

1. **Root and Zygisk.** Root the device with Magisk, enable **Zygisk** in Magisk Settings, and reboot.
2. **Kernel module.** Ensure `dvfel.ko` is loaded and `/dev/dvfel` is accessible. Without it, P7 FEL streams fall back to Profile 8.1 conversion (`DVFP_MODE_CONVERT`, base layer only).
3. **This module.** Build or download `cube3-kodi-fel-<version>.zip`, then install via Magisk or `adb`:
   ```sh
   adb connect <box-ip>:5555
   adb push dist/cube3-kodi-fel-<version>.zip /data/local/tmp/
   adb shell su -c "magisk --install-module /data/local/tmp/cube3-kodi-fel-<version>.zip"
   adb reboot
   ```
4. **Kodi.** Verify the required settings above and play a Dolby Vision Profile 7 title in stock Kodi (`org.xbmc.kodi`).

### Check it is working

```sh
adb shell su -c "logcat -s KodiFEL dvfelplay"
```

When Kodi launches, `KodiFEL` logs `libdvfelplay ... loaded, dvfel module '...', available 1` and `MediaCodec hooks installed (setup=3-arg, ...)` on Android 9. When a P7 FEL title starts with **Dolby Vision compatibility mode** OFF, `KodiFEL` logs `P7/unset-profile: probing AUs` (plus any decoder swap to `OMX.amlogic.dolby-vision.dvhe.decoder` or `c2.amlogic.dolby-vision.dvhe.decoder` on Codec2) followed by `probe: profile 7 el_type 2 has_el 1 ...` and `FEL on: 3840x2160 ...`. MEL and P7 without an available `dvfel.ko` log the 8.1 conversion instead, and P5/P8 titles switch to passthrough after the first RPU probe.

### Turn it off / uninstall

- Off: toggle it in Magisk → Modules, or `adb shell su -c "touch /data/adb/modules/cube3_kodi_fel/disable"`, then reboot.
- Uninstall: remove it in Magisk → Modules, or `adb shell su -c "touch /data/adb/modules/cube3_kodi_fel/remove"`, then reboot.

## Unset-profile probing vs `signde/xbmc`

When **Dolby Vision compatibility mode** is OFF in stock Kodi 22 RC2 (`DVDVideoCodecAndroidMediaCodec.cpp`), Kodi leaves `profile = 0` and omits the `"profile"` key from `MediaFormat` (`req.profile == -1`) for HEVC Dolby Vision (`video/dolby-vision`), while setting `profile = 0x400` for AV1 DV Profile 10.

- `codec_policy.hpp` treats `req.profile == -1` on non-secure Amlogic `video/dolby-vision` decoders as HEVC DV (swapping `dav1`/`dvav` -> `dvhe` if needed, while leaving AV1 DV `0x400` untouched).
- Unlike explicit `kDvheDtb` (`0x80`), `"profile"` is **not** rewritten to `0x100`; instead `StateProbingP7` probes the first access units via `dvfp_probe()` and opens `DVFP_MODE_FEL` (or `DVFP_MODE_CONVERT` for MEL / missing `dvfel.ko`) when `info.profile == 7`, or transitions to `StatePassthrough` for P5/P8.
- This matches `signde/xbmc`'s MediaCodec P7 handling directly inside stock `org.xbmc.kodi` without requiring a custom Kodi APK fork or TinyPPI HUD overlay.

## How it works

- **Unified decoder family policy (`jni/codec_policy.hpp`)**: Handles both `OMX.amlogic.*` (`gazelle`) and `c2.amlogic.*` decoder families. Excludes `.secure` decoders and `nameIsType == true` calls. If `swapCodecTo` fails (for instance against Cube 3's single-instance `OMX.amlogic.dolby-vision.dvhe.decoder`), `finalizeSwapResult` cancels MIME/profile rewrites and P7 FEL activation so the original decoder is never half-configured.
- **Zygisk & JNI hooks (`jni/kodi_fel.cpp`)**: Probes `MediaCodec.native_setup` arity (`(Ljava/lang/String;ZZ)V` on API 26–30 vs `(Ljava/lang/String;ZZII)V` on API 31+), pre-verifies all 9 `MethodID`s before hooking, rolls back partial hooks if any `fnPtr` fails to bind, and tracks per-codec state via `std::shared_ptr<CodecSlot>` (`jweak` GC-pruned) and `std::variant` (`StateInactive`, `StateProbingP7`, `StateActiveFel`, `StatePassthrough`).
- **FEL loader & RAII handle (`jni/fel_engine.hpp`)**: Stages `libdvfelplay.so` from the module directory in `preAppSpecialize`, loads via `memfd_create` + `android_dlopen_ext` in `postAppSpecialize` with an automatic `<appDataDir>/code_cache/.dvfelplay.so` fallback (`open` → `write` → `dlopen` → `unlink`) if FireOS SELinux blocks `memfd` execution, and wraps `dvfp*` in a move-only `FelHandle` RAII guard.

## Building from source

Needs Android NDK (auto-detected from `$NDK`, `$ANDROID_NDK_HOME`, `$ANDROID_NDK_ROOT`, `/c/Android-SDK/ndk/*`, `/mnt/c/Android-SDK/ndk/*`, or `$HOME/android-ndk/*`). Works on Linux, macOS, WSL, and Windows (Git Bash).

```sh
./build.sh   # -> dist/cube3-kodi-fel-<version>.zip
```

When a C++17 host compiler (`g++` or `clang++`) is in `PATH`, `build.sh` compiles and runs `tests/codec_policy_test.cpp` before building the NDK binaries (`zygisk/armeabi-v7a.so` and `zygisk/arm64-v8a.so`).

## Credits

- **[kushmint](https://www.reddit.com/user/kushmint/)** for the original Zygisk `MediaCodec` hook modules (`ONN4k-StremioPatchModule` / `ONN4k-SynclerPatchModule`).
- **[signde/firetv-passthrough](https://github.com/signde/firetv-passthrough)** for the Fire TV Cube 3 `dvfel.ko` kernel helper, `/dev/dvfel` interface, `libdvfelplay` integration, and [signde/xbmc](https://github.com/signde/xbmc) Kodi FEL reference.

## License

GPL-2.0-or-later (see [LICENSE](LICENSE)), since it drives `libdvfelplay` (GPL-2.0-or-later).
`jni/zygisk.hpp` is the Magisk Zygisk API header by John Wu, under its own permissive license.
