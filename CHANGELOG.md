# Changelog

All notable changes to TomsStorageNH.

## [1.1.1] - 2026-12-31

### Added
- Configurable Wireless Terminal range per tier (`wirelessRangeLevel1` to `wirelessRangeLevel4`), from 8 to 1024 blocks. Defaults remain 16, 32, 64 and 128.

## [1.0.0] - 2026-12-20

### Added
- Config options `throttleRescan` (default true), `rescanIntervalTicks` (default 10, range 1 to 200) and `skipUnchangedSync` (default true).

### Changed
- Connector item snapshot is now throttled. Set `throttleRescan=false` or `rescanIntervalTicks=1` for the old every-tick behaviour. Outside changes (for example from a hopper) may take up to `rescanIntervalTicks` ticks to show in a connector-attached terminal. Terminals attached directly to a chest are not throttled.
- Terminal sync skips the per-tick item comparison when the connector snapshot has not been rebuilt, with a full comparison still forced every 40 ticks.
- Crafting Terminal batches grid changes when shift-clicking the result and caches the last recipe lookup for identical grids.
- Crafting Terminal auto-refill pulls the consumed item directly from the network or player inventory, falling back to a full snapshot for ore dictionary variants.
