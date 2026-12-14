# Gate fixer reply

`lym gate test --gate darn-write` passes and `lym loom lint-comments` is clean after two commits.

## Fixed

- `TestServer/RefusedLayoutNamesShowOnThePage`: a product fault.
  The default `Now` layout grew to three tiles, so any `view.yaml` whose first layout held fewer was refused with "missing keys".
  `view.layouts` is now an open map (`viewconfig.ConfigOpenMaps`, registered in `configreg`), so a file's layouts replace the default whole.
  This also means a tile that lacks a key is no longer refused by the config load; layout validation judges the parsed tile.
  `TestLookup` gained a `view` row.
  The server test itself is unchanged.
- `TestGateRows_ShowTheHubsRunsInFlightAndOfTheLastDay`: a fault in the test's setup.
  A run record's file name comes from its write time, tier and process, and the test wrote all records at one time,
  so the 30-hour-old `tier1` record overwrote `landed`.
  Each record is now written at its own end time.
  No assertion changed.

## Left

Nothing.
