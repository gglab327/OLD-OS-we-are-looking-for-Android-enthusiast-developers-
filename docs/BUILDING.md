# Build Status and Environment Notes

## Current status

OLD OS does not yet provide a verified, reproducible build procedure or an installable release. This document is a placeholder for validated instructions.

## Legacy environment

Historical Android 4.4 build instructions may depend on old compiler, Java, Python, GNU Make, and host operating-system versions. These dependencies can be unsupported and may contain security weaknesses.

Use a dedicated, isolated virtual machine or container for legacy build work. Do not expose an obsolete build environment directly to untrusted networks or use it to store sensitive credentials.

## Instructions that must be documented

Before a build can be called reproducible, this page should specify:

- Exact source revision and manifest.
- Host operating system and architecture.
- Required packages and exact toolchain versions.
- Environment setup commands.
- Build commands and expected outputs.
- Checksums or other verification for build artifacts.
- Known build failures and workarounds.

## Reporting results

A successful command on one workstation is not sufficient evidence of a reproducible build. Include the environment, source revision, logs, and verification steps when reporting results.
