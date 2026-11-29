# OLD OS

**Status: Planning / early development**

Languages: [English](README.en.md) | [Русский](README.md)

OLD OS is a community project exploring the revival and continued development of Android 4.4 KitKat, with an original interface and carefully documented device-compatibility work.

## Current status

This repository is the project starting point. No device is currently declared supported, and no reproducible build or installable release is published yet.

## Project goals

- Establish a maintainable project structure and contribution process.
- Investigate a reproducible Android 4.4-based build environment.
- Develop an original user interface while preserving clear separation from platform components.
- Evaluate device compatibility individually, including kernel, vendor components, HALs, drivers, bootloader, and partition layout.
- Document testing results and known limitations honestly.

## Proposed architecture

- **OLD OS Core** — platform foundation and system integration.
- **OLD OS Interface** — visual design and user-facing system components.
- **OLD OS Compatibility** — device-specific adaptations and hardware interfaces.
- **OLD OS Services** — optional service integrations, subject to compatibility and licensing.
- **OLD OS Build** — manifests, build instructions, and reproducible build tooling.

These are proposed project areas, not claims that the components are already implemented.

## Device support policy

Device support will be reported in three stages:

1. **Supported** — documented, repeatable testing has passed for the stated configuration.
2. **Testing** — active testing is underway; limitations may remain.
3. **Experimental** — an exploratory port exists but is not considered reliable.

A device will not be called supported based only on a successful boot.

## Important security note

Android 4.4 is obsolete and no longer receives modern platform security updates. OLD OS should not be used as a daily driver for sensitive accounts, private data, or security-critical tasks. Compatibility with current applications and online services is not guaranteed.

## Contributing

Contributions are welcome once the project structure and technical direction are established. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting work.

## License

No repository-wide license has been selected yet. Existing upstream components retain their original licenses. Do not assume that all project materials are available for unrestricted reuse until a license is explicitly added.

## Project links

- [Roadmap](docs/ROADMAP.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Device support policy](docs/DEVICE_SUPPORT.md)
- [Build status and notes](docs/BUILDING.md)
