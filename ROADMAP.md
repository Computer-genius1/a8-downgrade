# Project Roadmap

This roadmap describes planned development for the A8 Downgrade Tool. Priorities may change as technical research and hardware testing reveal what is feasible.

**Important:** A processor-family match does not establish downgrade compatibility. A device or firmware combination will only be labelled **Supported** after its exact model identifier, requirements, procedure, and end-to-end result have been verified.

## Version 1.0.0 — Initial stable foundation

- [x] Establish project scope and intended destination versions (iOS 8.4.1 and iOS 9.3.5)
- [x] Document the proprietary, free-to-use project model
- [x] Publish initial README and supporting documentation
- [x] Add a compatibility-status policy
- [ ] Complete a verified end-to-end downgrade workflow

Version 1.0.0 establishes the project and documentation baseline. It does not mean that every planned downgrade path is already implemented or verified.

## Version 1.1.0 — Reliability and usability

**Primary goal:** Make the tool clearly explain what a connected device can and cannot do before any operation begins.

- [ ] Detect a connected device and report its exact product/model identifier
- [ ] Display detected hardware and installed iOS version
- [ ] Add a compatibility checker based on verified device/firmware combinations
- [ ] Add preflight checks for required files, connectivity, and prerequisites
- [ ] Provide a guided workflow with clear steps and progress reporting
- [ ] Improve error messages with practical next steps
- [ ] Add diagnostic logs and an exportable report
- [ ] Redact unique device identifiers from exported diagnostics by default
- [ ] Add explicit backup and data-loss warnings before destructive operations

**Release gate:** Do not advertise a downgrade workflow as functional until it has passed end-to-end testing on the exact supported configuration.

## Version 1.2.0 — Firmware and recovery tools

**Primary goal:** Improve preparation and make failures easier to understand and recover from.

- [ ] Organize required firmware and supporting files
- [ ] Verify downloaded or user-provided files with published checksums
- [ ] Detect missing, incomplete, or corrupted files before starting
- [ ] Add a recovery and troubleshooting assistant
- [ ] Expand the known-issues database and troubleshooting guidance
- [ ] Improve log readability and diagnostic export
- [ ] Document safe exit and recovery procedures for each verified workflow

Firmware acquisition and verification must respect device compatibility and applicable distribution requirements. Never proceed with an unverified or mismatched file.

## Version 2.0.0 — Expanded, verified device support

**Primary goal:** Expand the tool only where independent device-specific research and physical testing support it.

- [ ] Reassess the supported device matrix using exact model identifiers
- [ ] Investigate additional A8-family configurations
- [ ] Investigate A8X devices, including iPad Air 2, as a separate hardware target
- [ ] Consider additional verified downgrade paths
- [ ] Improve modularity so device-specific workflows remain isolated
- [ ] Publish a comprehensive compatibility matrix and test history
- [ ] Provide a polished, consistent user interface

Version 2.0.0 is an aspiration, not a promise that every listed device or firmware combination will be supported.

## Technical work priorities

1. **Research first:** establish whether a technically valid downgrade path exists for each exact device and target firmware.
2. **Identify precisely:** use hardware identifiers and relevant device configuration, not just the marketing name or chip family.
3. **Protect the device:** implement preflight checks, backups/warnings, safe failure handling, and recovery guidance.
4. **Test on hardware:** record the device identifier, starting firmware, target firmware, method, result, and known limitations.
5. **Release responsibly:** publish only verified functionality, clear requirements, checksums, and known issues.

## Compatibility status definitions

| Status | Meaning |
| --- | --- |
| Planned | A device or feature is a research target; no compatibility claim is made. |
| Investigating | Research is underway, but a complete method has not been verified. |
| Experimental | A method exists but has incomplete testing or known limitations. |
| Supported | The exact configuration has passed documented end-to-end testing. |
| Unsupported | Research indicates the configuration cannot be supported by the current project method. |

## Current research targets

| Device | Chip family | Current project status |
| --- | --- | --- |
| iPhone 6 | A8 | Planned; downgrade path unverified |
| iPhone 6 Plus | A8 | Planned; downgrade path unverified |
| iPad Air 2 | A8X | Separate research target; unverified |
| Other A8-family devices | A8 | Evaluate individually; unverified |

## Release policy

- Roadmap items are plans, not guarantees.
- Do not infer compatibility from a shared processor alone.
- A release must identify tested device/firmware combinations and known limitations.
- Any destructive operation must clearly warn about possible data loss.
- The project remains proprietary and free to use under its published terms.
