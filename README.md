# TwinSignal Firmware Updates

**Official public distribution of compiled, signed firmware updates for the TwinSignal motorcycle lighting controller.**

Updates are delivered to the controller over Bluetooth LE by the PulseShift Android companion app (in TwinSignal product mode). This repository is the update source the app checks for new stable firmware releases.

> TwinSignal firmware is open source under Apache-2.0 (see the
> [TwinSignal source repository](https://github.com/iamaritrasaha/TwinSignal)).
> This repository publishes **compiled release binaries and their signed metadata only** —
> no signing keys, build files or development materials. The firmware's license applies to
> the binaries distributed here.

## At a glance

| | |
| --- | --- |
| Controller | ESP32-C3 Super Mini, 4 MiB flash |
| OTA layout | `esp32c3-supermini-4m-dual-1280k`, dual 1,280 KiB application slots |
| Metadata schema | `TwinSignal-ota.json` schema 1, signed with ECDSA P-256 |
| Package authentication | TSOT signature trailer: ECDSA P-256 over SHA-256, plus CRC-32 |
| Delivery | Bluetooth LE, driven by the PulseShift Android app (TwinSignal mode) |
| Update type | Application-only package, up to 1,280 KiB per slot |
| Trust root | Independent TwinSignal P-256 key — never shared with PulseShift |

## What this repository contains

```
TwinSignal-OTA/
├── README.md
├── CHANGELOG.md
├── releases/
│   └── v<version>/
│       ├── TwinSignal.signed.bin       Compiled application firmware with its TSOT signature trailer
│       ├── TwinSignal-ota.json         Signed release metadata: version, layout, size, SHA-256, notes
│       ├── TwinSignal-ota.json.sig     Detached signature over the manifest
│       └── SHA256SUMS.txt              SHA-256 checksums of the files above
└── tools/
    └── verify_release.py               Optional offline verification script (public material)
```

The **Releases** tab is the authoritative update channel. The Android app reads stable
`vX.Y.Z` releases and their assets. The copies under `releases/` are the same byte-for-byte
files, kept for direct download and auditing. Draft releases and pre-releases are ignored by
the app.

## How an update reaches your controller

1. The PulseShift Android app (TwinSignal product mode) checks the latest stable release in this repository.
2. The app downloads `TwinSignal-ota.json` and `TwinSignal-ota.json.sig` and verifies the
   manifest signature against the TwinSignal OTA trust anchor that is built into the app.
3. The app validates the manifest: firmware version, hardware layout, chip, slot size,
   package size and SHA-256 digest.
4. The app downloads `TwinSignal.signed.bin` and streams it to the controller over BLE
   (`0x60` begin → `0x61` data → `0x62` end).
5. The controller independently re-verifies the TSOT trailer — container magic, ESP32-C3
   chip id, CRC-32 and the ECDSA-P-256 signature against the public key compiled into its
   own firmware — before it accepts the image, then reboots into it.
6. On the next connection the app sends the OTA confirm command (`0x64`); until then the
   bootloader would roll back to the previous slot if the device restarted.

Verification is **end to end and independent on both sides**: a package cannot be accepted
by the app unless it is signed with the TwinSignal key, and the controller re-checks the
same signature itself before installing it.

## Trust separation from PulseShift

TwinSignal and PulseShift are separate products with separate trust roots:

| | PulseShift | TwinSignal |
| --- | --- | --- |
| Trust anchor | PulseShift P-256 key | TwinSignal P-256 key |
| Container magic | `PSOT` | `TSOT` |
| Manifest domain | `PulseShift OTA manifest v1\0` | `TwinSignal OTA manifest v1\0` |
| Target chip | ESP32 (chip id 0) | ESP32-C3 (chip id 5) |
| Update repository | PulseShift-OTA | TwinSignal-OTA |

A package from one ecosystem is rejected by the other at the chip-id and trailer checks —
it can never reach signature verification. No key, manifest, package or repository from
either product is valid for the other.

## Verifying a release yourself

```bash
pip install cryptography
python tools/verify_release.py .
```

The script verifies every release directory against the TwinSignal trust anchor above and
needs no private key.

## License

Firmware binaries distributed here are built from the TwinSignal sources and are licensed
under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0). The repository metadata
and tooling: Apache-2.0 as well. See the TwinSignal source repository for the full license
structure.
