# Swift OS

**A lightweight, modern, Rust-powered desktop operating system.**

[![Version](https://img.shields.io/badge/version-0.8.2-blue)](https://github.com/ax1ron/Swift-OS/releases)
![Status](https://img.shields.io/badge/status-Active_Development-orange)
![Language](https://img.shields.io/badge/language-Rust-orange)
![Kernel](https://img.shields.io/badge/kernel-Linux-blue)
![Base](https://img.shields.io/badge/base-Debian-red)
![License](https://img.shields.io/badge/license-SOSL--1.0-lightgrey)

## About

Swift OS is an independently developed, Debian-based desktop operating system focused on performance, simplicity, security, and modern desktop experiences.

Our goal is to combine the flexibility of Linux, the familiarity of modern desktop operating systems, and the efficiency of Rust into a unified operating system with its own identity.

Rather than relying entirely on an existing desktop environment, Swift OS develops its own desktop shell, window management, system applications, and user interface.

Swift OS is currently under active development.

## Our Philosophy

- **Performance First** — A responsive operating system without unnecessary resource consumption.
- **Modern Design** — A consistent, intuitive, and professional desktop experience.
- **Rust-Powered** — Native system components developed primarily in Rust.
- **Compatibility** — Support for Linux applications and selected Windows applications.
- **Security** — System integrity, user privacy, and secure software management.
- **Simplicity** — Essential features without unnecessary software or background services.

## System Architecture

| Component | Technology |
|---|---|
| Kernel | Linux |
| System Base | Debian |
| Primary Development Language | Rust |
| Desktop Environment | Swift Desktop |
| Window Management | Swift OS Window Management |
| File Manager | Swift Explorer |
| System Settings | Swift Settings |
| System Monitoring | Swift Task Manager |
| Linux Package Management | APT / dpkg |
| Windows Compatibility | Wine |
| Default Browser | Brave |
| Icon Theme | Papirus |
| Default Appearance | Dark Mode |

## Desktop Experience

Swift OS is developing a unified desktop experience featuring:

- Custom desktop shell and window management.
- Application launcher and system search.
- Configurable taskbar and Dock layouts.
- Window snapping and application grouping.
- File management with Swift Explorer.
- Centralized system configuration.
- Detailed system resource monitoring.
- Turkish and English language support.
- Modern dark and light appearance options.
- Integration with native Linux and compatible Windows applications.

Feature availability and stability may vary between development builds.

## Application Compatibility

Swift OS uses Linux software infrastructure and Wine to provide compatibility with a broad range of applications.

### Linux Applications

Supported or actively developed package formats include:

- DEB
- Native Linux ELF executables
- AppImage
- Flatpak
- RPM through isolated compatibility mechanisms

### Windows Applications

Windows application compatibility is provided through Wine.

Development areas include:

- Windows EXE applications.
- MSI installers.
- 32-bit and 64-bit applications.
- Windows DLL compatibility.
- DirectX compatibility through Wine-related technologies.
- Steam and Proton integration.

Not every Linux or Windows application is guaranteed to work. Compatibility depends on application requirements, drivers, and the current Swift OS build.

## Performance

Swift OS is designed to remain lightweight and responsive, including on systems with limited hardware resources.

Our optimization priorities include:

- Low idle memory consumption.
- Minimal background CPU usage.
- Fast startup and application launch times.
- Efficient native Rust components.
- On-demand system services.
- Reduced unnecessary rendering.
- Hardware acceleration where supported.
- Responsive window management.
- Minimal unnecessary dependencies.

Our idle memory target is approximately 400 MB or lower under suitable test conditions.

Performance targets are development goals, not guaranteed benchmarks. Actual results depend on hardware, drivers, configuration, and installed software.

## Screenshots

Official screenshots will be added following the completion and validation of the current desktop redesign.

## Download

Official releases and installation images will be available through GitHub Releases.

[View Swift OS Releases](https://github.com/ax1ron/Swift-OS/releases)

Always download Swift OS from official distribution channels.

## Installation

Swift OS is intended to be distributed as a standalone bootable ISO image.

### Virtual Machine Installation

1. Download the latest official Swift OS ISO.
2. Create a new virtual machine using VirtualBox or QEMU.
3. Configure the virtual CPU, memory, and storage.
4. Attach the Swift OS ISO as bootable installation media.
5. Start the virtual machine.
6. Follow the available installation instructions.

### Physical Computer Installation

Physical installation support is currently undergoing development and validation.

When using a release that has been verified for physical installation:

1. Download the official ISO.
2. Verify its SHA-256 checksum.
3. Create a bootable USB drive using a compatible tool.
4. Restart your computer and open its boot menu.
5. Select the USB drive.
6. Follow the installation instructions.

**Warning:** Swift OS is development-stage software. Installation may modify or erase storage devices. Always back up important files before proceeding.

Do not install an unverified development build on your primary computer.

## Recommended Test Environment

| Component | Suggested Configuration |
|---|---|
| Architecture | x86-64 |
| CPU | 2 or more cores |
| RAM | 4 GB |
| Storage | 20 GB virtual disk |
| Display | 1920 × 1080 |
| Virtualization | VirtualBox or QEMU |

These are suggested development and testing configurations, not finalized minimum system requirements.

## Security

Security is an important part of Swift OS development.

Our security development priorities include:

- User account isolation.
- Secure authentication.
- File and process permissions.
- Software package verification.
- Network protection.
- Dependency security auditing.
- System recovery.
- Secure updates.
- Disk encryption support.

Swift OS has not completed a comprehensive independent security audit.

Please do not rely on development builds for security-critical or production workloads.

Security vulnerabilities should be reported privately through an authorized project communication channel where available. Avoid publishing sensitive exploit details in public issues.

## Development Status

**Current development version: v0.8.2**

Swift OS is currently in its pre-release development stage.

Current priorities include:

- Comprehensive system stability testing.
- Standalone ISO and installation reliability.
- Professional desktop redesign.
- Improved application window decorations.
- Reduced memory and CPU consumption.
- Hardware and driver compatibility.
- Security auditing and vulnerability fixes.
- Linux and Windows application compatibility.
- Release preparation and documentation.

Some features remain experimental, incomplete, or unverified on physical hardware.

## Roadmap

| Version | Planned Focus |
|---|---|
| v0.8.2 | Security, stability, desktop redesign and optimization |
| v0.8.3 | Desktop refinement and user experience |
| v0.8.4 | Networking and hardware compatibility |
| v0.8.5 | Application ecosystem and developer tools |
| v0.8.6 | Advanced system optimization |
| v0.8.7 | Security and update infrastructure |
| v0.8.8 | Accessibility and internationalization |
| v0.8.9 | Pre-release validation |
| v0.9 | Public Beta |
| v0.9.5 | Release Candidate |
| v1.0 | Stable Release |

The roadmap is subject to change based on development progress and testing results.

## Source Code

Swift OS source code is publicly available for inspection, educational purposes, code review, and authorized contributions.

Public availability does not grant unrestricted rights to reuse, redistribute, rebrand, or commercially exploit original Swift OS materials.

Please review the LICENSE file before using the source code.

## Contributing

We welcome authorized contributions from individuals interested in improving Swift OS.

Contribution areas include:

- Rust development.
- User interface design.
- Performance optimization.
- Hardware compatibility.
- Security improvements.
- Bug reporting.
- Documentation.
- Translations.
- Application compatibility testing.

All contributions must comply with the Swift OS License and applicable contribution requirements.

## Reporting Bugs

When reporting an issue, please include:

- Swift OS version and build number.
- Hardware or virtual machine configuration.
- Steps to reproduce the problem.
- Expected and actual behavior.
- Relevant screenshots or logs.

Please remove personal information, credentials, and sensitive data before submitting reports.

[Report an Issue](https://github.com/ax1ron/Swift-OS/issues)

## Developers

Swift OS is founded and developed by:

- [ax1ron](https://github.com/ax1ron)
- zarv3n

## License

Copyright (c) 2027 ax1ron and zarv3n. All rights reserved.

Original Swift OS materials are governed by the **Swift OS License v1.0 (SOSL-1.0)**.

Swift OS is a **source-available project**, not an open-source project under the standard open-source definition.

The license permits source code inspection, educational review, authorized contributions, and personal non-commercial use of official releases.

Unauthorized reuse, redistribution, rebranding, and commercial exploitation of the Licensed Materials are prohibited, except where expressly permitted by the license or applicable law.

See the [LICENSE](LICENSE) file for the complete licensing terms.

## Third-Party Software

Swift OS incorporates independently licensed software, including components from the Linux, Debian, Wine, Rust, Brave, and Papirus ecosystems.

All third-party components retain their respective copyright notices and licensing terms.

The Swift OS License does not override rights granted under applicable third-party licenses.

## Disclaimer

Swift OS is currently experimental software provided without warranties, to the extent permitted by applicable law.

The developers do not guarantee compatibility with every hardware configuration, application, or installation environment.

Always maintain backups of important data before installing or testing Swift OS.

## Official Project

https://github.com/ax1ron/Swift-OS

---

**Swift OS — Built for speed. Designed for simplicity.**

Developed by ax1ron and zarv3n.

Copyright (c) 2027. All rights reserved.
