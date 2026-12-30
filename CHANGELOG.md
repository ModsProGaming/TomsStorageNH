# Changelog

## custom-modsy-1.1.1

### Features

- Wireless Terminal range is now configurable per tier with `wirelessRangeLevel1` to `wirelessRangeLevel4`. Defaults are unchanged (16, 32, 64 and 128 blocks). Each value accepts 8 to 1024 blocks.

## custom-modsy-1.0.0

### Performance

- Connector item snapshot is now throttled. New config options `throttleRescan` (default true) and `rescanIntervalTicks` (default 10, range 1 to 200). Set `throttleRescan=false` or `rescanIntervalTicks=1` for the old every-tick behaviour.
- Terminal sync skips the per-tick item comparison when the connector snapshot has not been rebuilt (`skipUnchangedSync`, default true). A full comparison is still forced every 40 ticks as a safety net.
- Crafting Terminal: shift-clicking the result slot no longer runs a full recipe search for every grid edit. Grid changes are batched, and the last recipe lookup is cached for identical grids.
- Crafting Terminal: auto-refill now pulls the consumed item directly from the network or player inventory instead of scanning the whole network for each craft. The old snapshot path remains as a fallback for ore dictionary variants.

### Notes

- Terminals attached directly to a chest (no connector) are not throttled.
- Items changed outside the terminal (for example by a hopper) may take up to `rescanIntervalTicks` ticks to show in a connector-attached terminal.
