# Compatibility

## Current status

**No device/firmware combination is currently marked as verified by this project.** The devices and firmware versions below are research targets, not a promise that a downgrade can currently be performed.

| Device family | Chip | Intended destinations | Project status |
| --- | --- | --- | --- |
| iPhone 6 | A8 | iOS 8.4.1 / iOS 9.3.5 | Planned; unverified |
| iPhone 6 Plus | A8 | iOS 8.4.1 / iOS 9.3.5 | Planned; unverified |
| iPad Air 2 | A8X | Requires separate compatibility research | Not confirmed |
| Other A8-family devices | Varies | To be determined | Not evaluated |

> Important: iPad Air 2 uses the A8X chip, not the A8. It is listed as a related research target and must not be assumed compatible with an A8-only method.

## What must be checked

Before a device can be marked supported, the project must establish:
- Exact product identifier (for example, the model identifier reported by the device).
- Chip and board configuration.
- Current firmware and intended destination firmware.
- Required firmware files and whether the downgrade path is technically available.
- Required exploit / boot-chain conditions and any device-specific limitations.
- Successful end-to-end testing, including boot and basic functionality after downgrade.
- A documented recovery procedure if the process fails.

## Reporting compatibility

When reporting a test, include the exact device model identifier, current iOS version, destination version, computer/OS used, tool version or commit, result, and relevant error output. Do not post serial numbers, IMEI, ECID, or other unique device identifiers publicly.
