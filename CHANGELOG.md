# TwinSignal OTA Changelog

All notable firmware releases distributed through this repository.

## [1.7.2] — Built-in startup animation palettes & preview wrap fix

- Built-in per-effect RGB palettes (`primary`, `secondary`, `accent`) for startup animations `3..29`, looked up once per frame in `twinsignal_startup_fx.h` and `renderSpinUpStrip()`. Red-led palettes preserved for Predator Hunt (`7`), Predator Slam (`10`), Lock-On (`25`), Sniper (`26`), and Corner Draw (`29`).
- Legacy startup effects `0..2` remain byte-identical and continue using the stored `startupColor`. `startupColor` remains in NVS and the BLE protocol untouched and is ignored during playback of `IDs 3..29`.
- Fixed the hardware preview cycle-wrap bug in `renderPreviewStartupCycle()` where timed startup effects reset their FX decay accumulators on every frame after cycle 1; `reset()` now fires only on wrap, effect switch, or preview restart.
- BLE protocol remains `3.8` (`TS_FEATURE_MASK_V3_8 = 0x0007FFFF`). Brake, indicator, tail, auth, OTA, NVS, and startup guard constants (`8000 us / 3 frames`) are byte-identical to `v1.7.1`.
- Full host suite: `ALL HOST TESTS PASSED` (`main` `8,215`, `brake_enabled` `8,413`, `debug_diag` `8,413`, `px12` `8,413`, `px14_22` `9,552`, `px14_22_nobrk` `9,356`, `px24` `10,945`, `nostartup` `3,259`, `brake_high` `8,413`, `production_cfg` `8,413`, `startup_debug_tools` `8,425`, `test_animation` `163`, `test_custom_animation` `676`, `test_sign_firmware.py` `6/6`, invalid-config compile-fail `18/18`).
- Production ESP32-C3 build (`TWINSIGNAL_BUILD_CFG:brk_en=1;brk_lvl=HIGH`): payload `756,656` B (`15e76ad48205ab609a054ca7c085ee11dbfb68b219631d3c53379d72c2882c2b`), signed package `756,732` B (`36aeba497dc30f649ef30a7b49552c33328503109d2de5250d31331988814817`, CRC32 `0x5C85F3B5`).
- Firmware source commit: `154531a0bc0bcf759b0a40c1b8bb1a4fc5ded827` (tag `v1.7.2`, branch `release/v1.7.2`).
- On-bike validation: PERFORMED (passed owner on-bike test prior to publication).

## [1.6.4] — OTA recovery hardening, startup presets and OTA LED progress

- Fix the "rejected Command status 0x1 (INVALID_PARAM)" failures on preview and configuration commands that select the seven app-side startup presets: startup effect codes 3 through 9 now have on-device renderers ported from the PulseShift preview pipeline, so the controller renders the same frames the phone previewed. Codes above 9 are still rejected and legacy migration still clamps out-of-range values to the comet fill preset.
- Custom startup presets run on the same 1550 ms startup cycle and render funnel as the built-in presets, so boot playback, hardware preview and safety arbitration behave identically for all ten presets and the startup clock still completes exactly once without restarting.
- Add OTA transfer progress on both LED strips: a cyan progress bar while the transfer is active, a solid green flash for the verified image awaiting reboot, and a 2-second red blink for an abandoned transfer. Safety inputs always take the strips back immediately.
- Harden OTA recovery: once END is accepted the install is definitive, so a lost confirm acknowledgement is recovered by reconnecting, re-authenticating as Owner and re-sending the idempotent confirm instead of re-transferring the firmware. CONFIRM is rejected with INVALID_STATE while a transfer is active, sessions silent for 30 seconds are auto-aborted, and an unconfirmed image can never be silently overwritten by a new transfer.
- Preserve the production brake configuration (`TWIN_PRODUCTION_BUILD=1`, `TWIN_ENABLE_BRAKE_INPUT=true`, `TWIN_BRAKE_ACTIVE_LEVEL=HIGH`, marker `TWINSIGNAL_BUILD_CFG:brk_en=1;brk_lvl=HIGH`), the GPIO map and the safety priority of brake, indicators and hazards over custom animation playback.
- Full host suite: ALL HOST TESTS PASSED across all build variants (main 3178 checks; brake-enabled 3357; debug-diag 3357; animation suite 149; custom animation suite 674) with new OTA session lifecycle policy tests (confirm gating, 30 s stall boundary, millis() wraparound). Production ESP32-C3 build verified: 736288 B payload, TSOT signature + CRC32 + SHA-256 validated on-device.
- Firmware source commit: `99aca67f12c4b353f782ab0c5b097729395b9684`.
- Physical ESP32-C3 validation: PERFORMED. The full supervised OTA of this exact package completed in one run with recovery confirmation on hardware (identity v1.6.4, protocol 3.7), duplicate CONFIRM verified idempotent, and startup effect codes 3..9 accepted and 10 rejected on the flashed device. Physical brake input conditioning on a real motorcycle electrical system remains NOT PERFORMED and is required before road deployment.

## [1.6.3] — Boot animation & startup safety fixes

- Fix the boot animation experience: a plain "Save to Controller Flash" from the companion app no longer arms boot persistence, so the startup greeting plays once and the controller settles into normal idle instead of replaying the saved animation in a loop after every reboot. Boot persistence is armed only by the explicit Boot action or the documented phone-backup restore flow.
- Make the startup greeting yield to left indicator, right indicator and hazard input exactly as it already did for brake: safety rendering takes the strips immediately, while the startup clock keeps advancing in the background and still completes exactly once without restarting.
- Preserve the startup animation lifecycle guarantees with deterministic host tests: single-shot completion across repeated main-loop iterations, indicator and hazard interruption with safety priority preserved, and a fresh lifecycle after reset.
- Consolidate firmware internals without protocol change: shared authentication queue processing, per-opcode animation library dispatch, phased initialization, shared flash erase/write/readback verification, and deduplicated CRC32 and clamp/smoothstep helpers.
- Preserve the production brake configuration (`TWIN_PRODUCTION_BUILD=1`, `TWIN_ENABLE_BRAKE_INPUT=true`, `TWIN_BRAKE_ACTIVE_LEVEL=HIGH`, marker `TWINSIGNAL_BUILD_CFG:brk_en=1;brk_lvl=HIGH`) and the safety priority of brake, indicators, and hazards over custom animation playback.
- Full host suite: ALL HOST TESTS PASSED (main 3060 checks; custom animation suite 674 checks). Production ESP32-C3 build verified: marker present, TSOT signature, CRC-32, and SHA-256 validated.
- Firmware source commit: `a61193decbb95f5f3be462a7bb153933f95c5eb4`.
- Physical ESP32-C3 validation: NOT PERFORMED. Physical brake input conditioning on a real motorcycle electrical system is required before road deployment.

## [1.6.2] — Verified animation library persistence & selection

- Fix the persistent animation library selection path: SAVE (`0x7D`) and SELECT (`0x7F`) now always store the selection, so the controller's stored selection matches the animation that is actually activated and the last activated animation resumes after reboot.
- Add `TSLIB` serial diagnostics for save, select, store readiness, and boot restore, making every library stage observable on the controller.
- Add a 16-slot distinctive A/B select/reboot lifecycle host test (fill all slots, reject a 17th save, upsert when full, reboot byte-parity readback, select A/B rendering assertions, delete with slot reuse) and a shared golden TSAN test vector (67 bytes, CRC32 `0x333C40B3`) asserted byte-for-byte by both the firmware and Android suites.
- Add Android-side controller flash library actions (play, stop, boot-select, verify, delete) with select-response validation against the requested slot and engine state.
- Preserve the production brake configuration (`TWIN_PRODUCTION_BUILD=1`, `TWIN_ENABLE_BRAKE_INPUT=true`, `TWIN_BRAKE_ACTIVE_LEVEL=HIGH`, marker `TWINSIGNAL_BUILD_CFG:brk_en=1;brk_lvl=HIGH`) and the safety priority of brake, indicators, and hazards over custom animation playback.
- Firmware source commit: `74132b6d289c89492b4e984c7831bdad61c52cac`.
- Physical ESP32-C3 validation: NOT PERFORMED. Physical brake input conditioning on a real motorcycle electrical system is required before road deployment.

## [1.6.1] — Production brake compile-time guards

- Require brake input enabled (`TWIN_ENABLE_BRAKE_INPUT=true`) and the qualified active-HIGH polarity (`TWIN_BRAKE_ACTIVE_LEVEL=HIGH`) for every `TWIN_PRODUCTION_BUILD` via `static_assert`; development builds may no longer be mistaken for production builds.
- Restrict the production build script to HIGH brake polarity and verify the embedded `TWINSIGNAL_BUILD_CFG:brk_en=1;brk_lvl=HIGH` marker in the release binary.
- Add discriminating compile-fail host test cases for brake input and polarity; full host suite passes.
- Add the GPIO3 brake input conditioner hardware qualification checklist (`docs/HARDWARE_VERIFICATION.md`).
- Firmware source commit: `c6e90be5634ac74da710db4068a28ad7339fc816`.
- Physical ESP32-C3 validation: NOT PERFORMED. Physical brake input conditioning on a real motorcycle electrical system is required before road deployment.

## [1.6.0] — Persistent animation library & BLE protocol v3.7

- Add persistent custom animation library operations (`0x7A`-`0x81`) with Owner authorization, package validation, and a 16-slot capacity.
- Store custom animations in crash-safe A/B sectors with CRC32, readback verification, and interrupted-write recovery that preserves the previous valid animation.
- Preserve the ESP32-C3 production brake configuration (`brk_en=1;brk_lvl=HIGH`) and safety priority for brake, indicators, and hazards over custom animation playback.
- Firmware source commit: `0788e4858247f6e27ac88bcc401243f74d12eaf2`.
- Physical ESP32-C3 validation: NOT PERFORMED. Power-cycle persistence, playback after reboot, interrupted-write recovery, BLE library operations, brake/indicator priority, LED output, and OTA update/rollback remain to be tested on hardware.

## [1.5.0] — Autonomous custom animation engine & BLE protocol v3.6

- Add BLE protocol v3.6 (`TS_FEATURE_CUSTOM_ANIMATION = 0x00010000`) with authenticated owner-only upload opcodes (`0x76` BEGIN, `0x77` DATA, `0x78` COMMIT, `0x79` CANCEL), preserving v3.5 (`0x70`–`0x75`) and legacy client compatibility.
- Implement fixed-memory RAM-only TSAN v1 parser and autonomous custom animation engine (Energy Spin-Up 6.0s multi-phase sequence and built-in presets) rendered strictly below brake, indicator, hazard, startup, and preview priorities.
- Preserve production ESP32-C3 Super Mini active-HIGH GPIO3 brake sensing (`TWIN_PRODUCTION_BUILD=1`, `TWIN_ENABLE_BRAKE_INPUT=true`, `TWIN_BRAKE_ACTIVE_LEVEL=HIGH`, `TWINSIGNAL_BUILD_CFG:brk_en=1;brk_lvl=HIGH`) and signed TSOT dual-slot rollback.
- Physical hardware validation: NOT PERFORMED (GPIO3 requires a conditioned 3.3V-safe signal: LOW released, HIGH pressed; never connect raw 5V or 12V to ESP32 GPIO).

## [1.4.1] — Production brake configuration & diagnostics

- Configure production ESP32-C3 Super Mini active-HIGH GPIO3 brake sensing (`TWIN_PRODUCTION_BUILD=1`, `TWIN_ENABLE_BRAKE_INPUT=true`, `TWIN_BRAKE_ACTIVE_LEVEL=HIGH`) with `INPUT_PULLDOWN` for conditioned 0 V released / ~2.76 V pressed hardware.
- Report explicit brake-input enable state (`TS_DIAG_BRAKE_INPUT_KNOWN` / `TS_DIAG_BRAKE_INPUT_ENABLED`) in BLE Diagnostics (`otaFlags`) and initialize live/diagnostic telemetry immediately on connect while preserving BLE protocol 3.5 compatibility and signed TSOT dual-slot rollback.
- Enforce strict `TWINSIGNAL_BUILD_CFG` build marker verification during production builds and OTA signing.
- Physical hardware validation: NOT PERFORMED (GPIO3 requires a conditioned 3.3V-safe signal: LOW released, HIGH pressed; never connect raw 5V or 12V to ESP32 GPIO).

## [1.4.0] — Autonomous animation engine

- Add authenticated BLE upload and local playback of validated animation sequences (BLE protocol 3.5).
- Support ONCE and LOOP playback, runtime controls, and capability/status reporting while preserving hardware brake and indicator priority.
- Retain the existing signed OTA format, dual-slot rollback behavior, and previous BLE commands.

## [1.3.1] — GPIO3 brake input correction

- Enable brake input by default on GPIO3 with active-HIGH polarity and an internal pulldown.
- Preserve existing brake, tail-light, indicator-priority, BLE and OTA behavior.

## [1.0.0] — Initial release

First signed OTA release of the TwinSignal controller firmware (BLE-integrated build).

- Full standalone lighting behaviour: brake strobe, left/right indicators with amber sweep,
  hazards, startup comet animation on two WS2812B strips.
- BLE GATT service (`fe13d210-…-92782ecb4000`): live state, diagnostics, configuration,
  capabilities and device identity characteristics.
- Runtime configuration with NVS persistence, presets and restore-to-defaults.
- OTA updates in the TSOT container format (ECDSA P-256, ESP32-C3 chip-id validation),
  dual 1,280 KiB slots with bootloader rollback protection.
