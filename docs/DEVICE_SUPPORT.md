# Device Support Policy

Device compatibility is device- and variant-specific. Similar model names do not guarantee identical hardware or partition layouts.

## Support levels

### Supported

The stated device variant has documented, repeatable testing for the published build. Core hardware functions and installation/recovery procedures have been evaluated, and known limitations are disclosed.

### Testing

An active test build exists, but one or more important functions or reliability requirements remain unverified.

### Experimental

Work is exploratory. A build may be incomplete, fail to boot, or lack important hardware support. It is not intended for ordinary use.

## Required device record

Each device entry should include, where available:

- Manufacturer, exact model, and regional/board variant.
- SoC and architecture.
- Bootloader and recovery requirements.
- Kernel source and version.
- Vendor firmware and proprietary component provenance.
- Partition layout and flashing assumptions.
- Build revision and test date.
- Verified functions, failures, and known limitations.

## Testing principle

A successful boot alone does not establish device support. Never flash an experimental build without understanding the recovery path and the risk of data loss.
