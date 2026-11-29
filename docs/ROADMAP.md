# OLD OS Roadmap

This roadmap is provisional. Dates and milestones depend on source availability, maintainers, hardware access, and successful testing.

## Phase 1 — Project foundation

- Establish repository structure and contribution rules.
- Document project scope, security limitations, and licensing policy.
- Identify the Android 4.4 source baseline and its provenance.

## Phase 2 — Reproducible base build

- Document an isolated legacy build environment.
- Resolve required toolchain versions and dependencies.
- Produce and verify a repeatable baseline build before adding substantial customizations.

## Phase 3 — Interface prototype

- Define the original OLD OS visual direction.
- Prototype interface components separately where practical.
- Measure resource use and document platform integration requirements.

## Phase 4 — First device evaluation

- Select one technically feasible device based on available source, kernel, vendor components, and recovery/bootloader constraints.
- Create a device record and document all assumptions.
- Do not promise support before repeatable testing.

## Phase 5 — Experimental port and testing

- Attempt a device-specific port.
- Record boot, display, input, audio, connectivity, storage, and power-management test results as applicable.
- Publish known limitations and recovery guidance.

## Phase 6 — Community review

- Invite maintainers and testers.
- Triage issues and review contributions.
- Promote a device from Experimental to Testing or Supported only when documented criteria are met.

## Release principle

A milestone is complete only when its evidence and limitations are documented. The roadmap does not guarantee a working build or a release by a particular date.
