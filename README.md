# A8 Downgrade Tool

A project focused on helping owners of Apple devices powered by the **Apple A8 chip** downgrade to an earlier iOS release.

The tool is intended to support downgrading compatible A8 devices to either:

- **iOS 8.4.1**
- **iOS 9.3.5**

The goal is to make the downgrade process as clear and accessible as possible, with device checks, guided steps, and clear explanations of requirements and limitations.

## Target devices

The project is aimed at Apple A8-based devices, including:

- iPhone 6
- iPhone 6 Plus
- iPad Air 2
- Other devices powered by the Apple A8 chip, where compatibility is confirmed

Support may vary by exact device model and hardware configuration. The list above describes the intended device family, not a claim that every model has already been tested.

## Target iOS versions

| Destination | Status |
| --- | --- |
| iOS 8.4.1 | Planned target |
| iOS 9.3.5 | Planned target |

The project documentation and release notes will be updated as implementation and device testing progress. A listed destination should not be taken as a guarantee that a working downgrade is currently available.

## Project status

This repository is at the beginning of development. Implementation details, supported device identifiers, prerequisites, and tested downgrade procedures will be documented here as they are established.

## Video guide

A video guide has been shared as a helpful reference for the downgrade process:

[Watch the A8 downgrade guide on YouTube](https://www.youtube.com/watch?v=L9xpam8QLCU)

This is an external, community-provided resource and is not an official project tutorial. Review it carefully and confirm that its instructions apply to your exact device and intended iOS version before proceeding.

## Important notes

- **Back up your device first.** A downgrade can erase data.
- Check the exact device model and current iOS version before attempting any procedure.
- Downgrading can depend on device-specific exploits, firmware availability, signing status, and other technical requirements. Compatibility must be verified for each supported configuration.
- Do not assume that a method for one A8 device or iOS version will work on another.
- This project is unofficial and is not affiliated with or endorsed by Apple.

## Goals

- [ ] Identify and document supported A8 device models
- [ ] Verify the downgrade path to iOS 8.4.1
- [ ] Verify the downgrade path to iOS 9.3.5
- [ ] Implement clear device and compatibility checks
- [ ] Provide a guided, easy-to-follow workflow
- [ ] Test procedures on real supported hardware
- [ ] Publish usage instructions and known limitations

## Project access and licensing

This project will **not be open source**. The source code and implementation will remain proprietary and will not be published for public modification or redistribution.

However, the tool will be **free to use**. No purchase is required to use the released tool. Free to use does not mean open source, and does not grant permission to copy, modify, redistribute, or repackage the project or its source code.

## Feedback and bug reports

Issues, compatibility reports, and testing feedback are welcome. When reporting a result, include the exact device model, current iOS version, destination version, and any error messages.

## Disclaimer

Use this project at your own risk. Downgrading may cause data loss or leave a device unable to boot until it is restored. The project is provided as-is, without warranties. Always keep a current backup and read the instructions for your exact device before proceeding.
