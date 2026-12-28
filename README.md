# Hakios 16.5 · S20 FE research

![Status](https://img.shields.io/badge/status-experimental%20research-orange) ![Device](https://img.shields.io/badge/target-SM--G780G-blue) ![Boot](https://img.shields.io/badge/hardware%20boot-unverified-lightgrey)

An experimental attempt to port iOS 16.5 to the Samsung Galaxy S20 FE Snapdragon (SM-G780G). This repository is an initial public status record, not a usable operating system distribution.

**Do not install or flash this project.** A working hardware boot, a reproducible build, and a recovery procedure have not been verified. No boot images or firmware are published here.

## Evidence and limitations

The local V4 record reports that two written destinations were read back and matched the local files. It also explicitly says V4 boot on the phone was not verified. This is a project report, not independent proof that the system boots or functions. Menu images in the earlier documentation are from ARM64 emulation, not a device demonstration.

The local V4 notes describe a Mac-side scaling benchmark; they do not establish on-device frame rate, latency, thermals, or performance. Package installation, tweak compatibility, and connections to Sileo repositories were not tested.

## Compatibility

| Area | Status |
| --- | --- |
| SM-G780G Snapdragon | Intended research target; boot and device functionality unverified |
| Other S20 FE variants, including Exynos and 5G models | Unsupported; do not assume compatibility |
| Boot, dual boot and recovery | Unverified on hardware; no supported procedure |
| Touchscreen, display, Metal and performance | Implementations described locally; hardware operation unverified |
| Rootless Sileo and packages | Integration described locally; installation and repository access untested |
| Cellular, Wi-Fi, camera, audio, sensors and power | Not verified |

## Architecture under investigation

The local work includes an XNU-derived kernel tree, device drivers, a display path, boot selector, and rootless package integration. These are research components, not a validated end-to-end stack. Their provenance and licensing are being reviewed before source publication.

## Starting from stock

There is currently **no validated installation guide**. Before any future experiment, identify the exact model in Settings, make and verify an independent backup, and obtain the manufacturer's recovery guidance for that exact variant. Bootloader changes can erase data. Stop here: no flashing steps, update procedure, or restoration method for this project has been validated.

## Build, recovery and updates

No reviewed, reproducible build instructions or release artifacts are available yet. Do not use an unreviewed image. For a malfunctioning stock device, consult Samsung's model-specific support and recovery documentation rather than relying on this project.

## Version record

The local output contains an unversioned baseline and V2, V3 and V4 directories. V4 is the latest recorded experiment. Earlier differences and a complete V1–V4 changelog require further verification; version labels are not proof of successful hardware operation.

## Roadmap

Review provenance, licenses and sensitive material; publish only cleared source; establish reproducible builds; document a safe recovery strategy; then validate boot and each subsystem on the intended hardware. Installation documentation, screenshots, CI and an experimental release must follow evidence, not precede it.

## Credits and licensing

The local device-tree README identifies [Hakios legacy-hakios](https://github.com/ooosexgang/hakios-xnu-kernel/tree/legacy-hakios) as an upstream. The local kernel tree includes Apple's XNU license. Attribution and applicable terms for each component still require review; no blanket license is asserted for unpublished material. Apple, Samsung and their marks belong to their respective owners.

Proprietary firmware, personal data, credentials, private keys and unreviewed boot images are excluded from this repository.
