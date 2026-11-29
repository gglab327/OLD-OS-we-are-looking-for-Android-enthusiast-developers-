# Proposed Architecture

This document describes the intended separation of responsibilities. It is a proposal, not a description of implemented modules.

## OLD OS Core

The platform foundation: Android framework integration, system configuration, and shared build definitions. Changes should remain traceable to the selected upstream Android 4.4 baseline.

## OLD OS Interface

The visual and interaction layer: system UI, launcher-facing design, icons, typography, and other user-facing components. Interface work should avoid unnecessary changes to low-level platform behavior.

## OLD OS Compatibility

Device-specific adaptation: kernel configuration, vendor components, HALs, drivers, bootloader assumptions, partition layout, and device configuration. Compatibility must be evaluated per device and variant.

## OLD OS Services

Optional service integrations. Each integration must be reviewed for technical compatibility, maintenance status, privacy implications, and license requirements. No modern service compatibility is assumed.

## OLD OS Build

Source manifests, build instructions, toolchain documentation, reproducible build scripts, and release packaging.

## Design principles

- Keep upstream provenance visible.
- Prefer modular, reviewable changes.
- Document device-specific assumptions.
- Distinguish verified support from experimental work.
- Do not bundle third-party components without checking their licenses.
