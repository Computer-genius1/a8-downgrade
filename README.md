# A8 Downgrade Tool

<p align="center">
  <img src="assets/banner.svg" alt="A8 Downgrade Tool banner" width="100%">
</p>

<p align="center">
  <img src="assets/a8-logo.svg" alt="A8 Downgrade Tool logo" width="150">
</p>

A project focused on helping owners of compatible legacy Apple devices downgrade to an earlier iOS release.

The intended destination versions are:

- **iOS 8.4.1**
- **iOS 9.3.5**

The goal is to make any verified downgrade process clear and accessible, with device checks, guided steps, and honest explanations of requirements and limitations.

> **Development status:** Early development. No verified public executable or end-to-end downgrade workflow is currently published. Target versions and device families below are plans, not guarantees of compatibility.

## Target devices

The project is researching Apple devices in the A8 family, including:

- iPhone 6
- iPhone 6 Plus
- Other A8-family devices, where compatibility is established

**iPad Air 2 note:** iPad Air 2 uses the **A8X** chip, not A8. It is a related research target and requires separate compatibility work; do not assume an A8 method will work on it.

See [Compatibility](docs/COMPATIBILITY.md) for the current status and the evidence required before a device can be called supported.

## Target iOS versions

| Destination | Project status |
| --- | --- |
| iOS 8.4.1 | Planned target; unverified |
| iOS 9.3.5 | Planned target; unverified |

A target version should not be taken as a guarantee that a working downgrade is currently available.

## Documentation

- [Compatibility and device status](docs/COMPATIBILITY.md)
- [Installation](docs/INSTALLATION.md)
- [Usage workflow](docs/USAGE.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Project roadmap and planned versions](ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Project terms](TERMS.md)

## Development priorities

The next planned milestone is **1.1.0**, focused on device detection, compatibility and preflight checks, guided operation, and diagnostic logging. Later milestones may add firmware-file verification and recovery assistance. All features remain subject to technical feasibility and testing.

See the [full roadmap](ROADMAP.md) for version goals, release gates, and current device research status.

## Video guide

A community-provided video has been shared as a possible reference:

[Watch the A8 downgrade guide on YouTube](https://www.youtube.com/watch?v=L9xpam8QLCU)

This is **not** an official project tutorial. Confirm that its instructions apply to your exact device and destination iOS version before following them.

## Important notes

- **Back up your device first.** A downgrade can erase data.
- Check the exact device model and current iOS version before attempting any procedure.
- Downgrading can depend on device-specific boot-chain behavior, exploit availability, firmware files, and other technical requirements.
- Do not assume that a method for one device or iOS version will work on another.
- This project is unofficial and is not affiliated with or endorsed by Apple.

## Project goals

- [x] Establish project scope and target versions
- [x] Create initial documentation and project roadmap
- [ ] Confirm supported device identifiers and configurations
- [ ] Verify the downgrade path to iOS 8.4.1
- [ ] Verify the downgrade path to iOS 9.3.5
- [ ] Implement device and compatibility checks
- [ ] Implement a guided downgrade workflow
- [ ] Test procedures on real supported hardware
- [ ] Publish a verified public release

See the [full roadmap](ROADMAP.md) for phases and details.

## Project access

This project is **not open source**. The source code and implementation remain proprietary and are not being published for public modification or redistribution.

The released tool is intended to be **free to use**. No purchase is required. Free use does not grant permission to copy, modify, redistribute, sublicense, or repackage the project.

Read [TERMS.md](TERMS.md) before using an official release.

## Feedback and bug reports

Compatibility reports, issues, and testing feedback are welcome. Include the exact device model identifier, current iOS version, destination version, computer operating system, and error messages. Do not publish serial numbers, IMEI, ECID, or other unique device identifiers.

## Disclaimer

Use this project at your own risk. Downgrading may cause data loss or leave a device requiring recovery. The project is provided as-is, without warranties to the fullest extent permitted by law. Always keep a current backup and read the instructions for your exact device before proceeding.
