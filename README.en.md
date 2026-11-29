# OLD OS

**Status: Planning / early development**

OLD OS is a community project exploring the revival and continued development of Android 4.4 KitKat, with an original interface and carefully documented device-compatibility work.

## Current status

This repository is the project's starting point. No device is currently declared supported, and no reproducible build or installable release is published yet.

## Goals

- Establish a maintainable project structure and contribution process.
- Investigate a reproducible Android 4.4-based build environment.
- Develop an original user interface.
- Evaluate device compatibility individually, including kernel, vendor components, HALs, drivers, bootloader, and partition layout.
- Document test results and known limitations honestly.

## Proposed architecture

- **OLD OS Core** — platform foundation and system integration.
- **OLD OS Interface** — visual design and user-facing system components.
- **OLD OS Compatibility** — device-specific adaptations and hardware interfaces.
- **OLD OS Services** — optional service integrations, subject to compatibility and licensing.
- **OLD OS Build** — manifests, build instructions, and reproducible build tooling.

These are proposed project areas, not claims that the components are already implemented.

## Device support

Devices will be classified as **Supported**, **Testing**, or **Experimental** based on documented, repeatable testing. A successful boot alone does not establish support.

## Security warning

Android 4.4 is obsolete and no longer receives modern Android platform security updates. OLD OS should not be used as a daily driver for sensitive accounts, private data, or security-critical tasks. Compatibility with current apps and online services is not guaranteed.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting work. You can help with source research, build-system investigation, documentation, interface design, and device-compatibility research.

## License

No repository-wide license has been selected yet. Upstream components retain their original licenses. Do not assume all project materials are available for unrestricted reuse.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Build status](docs/BUILDING.md)
- [Device support policy](docs/DEVICE_SUPPORT.md)
