# TwinSignal OTA Changelog

All notable firmware releases distributed through this repository.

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
