# Legacy Wireless migration v2 patch proposal

This directory contains a narrowly scoped patch for the V3.2 standalone transaction guard.

## Purpose

Allow migration from a known legacy Wireless CarPlay implementation when the transaction snapshot contains a matching, verified pre-image. The change is deliberately limited to eight known WCP helper paths under `/mnt/ota` plus the AID-specific `/mnt/ota/wcp_receiver`.

Unknown OTA files and pre-existing Wireless JARs remain blocked. The existing mm-ipod preservation and connectionmanager protection are not relaxed.

## Validation performed

- Shell syntax check (`sh -n`).
- Local transaction harness checks for a valid backup, a missing backup, and a missing journal record.
- Manifest hashes and ZIP CRC checked for the tested package.
- Installed successfully on one VW Golf 7.5 MIB2 unit: MHI2_ER_VWG13_K4525_1, MU1367, AID 12.3 / 791.
- Wireless CarPlay worked after installation and restart.

Tested package SHA-256:
`7d79ce7d9d559ff1cb42eb917a82379688c9dcbdba37e6b7d2a7c3c3a63dc2f0`

## Scope and limitations

This is a patch proposal, not a release or a ready-to-flash package. It has been tested on one MU1367/791 unit only. Other firmware, MU and AID combinations have not been validated.

The patch was prepared against the transaction script layout used by the V3.2 standalone payload. The current repository tree stores that script under `standalone/SD_ROOT/`; review the patch against the current packaging layout and regenerate the applicable package manifests before merging or building a release.

Do not treat the transaction backup as a substitute for an independent backup of the unit.
