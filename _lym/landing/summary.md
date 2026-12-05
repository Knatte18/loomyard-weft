# Add the hub-wide area.enabled switch, off by default

A hub's area is no longer on merely because its area file exists.
It is on while the area file exists and the new hub-wide switch `area.enabled` is on.
The switch is off by default, so a hub runs with no area, as it did before the area, until its operator turns it on.

## What changes

- `internal/areaengine` gains the hub-wide `area` config module with the one key `enabled`.
  Its template is off, and the local layer refuses the module because the switch is a guard.
  `Enabled` reads the key from the hub's board config with no symbolic link followed, since agents write that file.
  `AreaOn` combines the area file and the switch, and reads the switch only when the area file exists.
- `IsAreaHub` takes the hub's path instead of its key and answers through `AreaOn`.
  A hub stays an area hub while a scope of its area holds a process,
  so turning the switch off, like removing the area file, ends the guard only once the area stops.
  A switch that cannot be read counts as on, because processes inside the area write it and could otherwise lift the guard.
  `hubregistry` and `hubgeom` go through the same function.
- `lym config area` shows and sets the switch like any hub key.
  A new `WriteNotice` on the config registry's `Module` puts a `notice` field in the write's envelope:
  the change takes effect at the hub's next start, and `lym area stop` ends an area that runs.
- The server boot reed is told (`hubgeom`) and the daemon-spawn check `RefuseSpawnOutsideArea` refuse a hub whose switch is on while it has no area file.
  The refusal names `lym area init`, and the way back, `lym config area --set enabled=false`.
  With the switch off the hub boots as before, whether or not it has an area file.
- `lym area init` refuses a hub that already has an area file, which the switch may hold off,
  and tells the operator to turn the switch on from the prime and run `lym area start`.
  The refusal of a verb run where no directory is an area hub names the switch too.
- `docs/overview.md`, `pattern/PATTERN-config-layers.md` and the package docs describe the switch.

## Design decisions

- One switch per hub, in the hub-wide config, rather than a flag per verb or the area file's presence alone.
  Choosing between an area and no area becomes one `lym config` call.
- The switch is read from the board config through `OpenRegularBeneath` (moved from `beneath.go` to `regularbeneath.go`),
  so a process outside the area follows no link an agent planted.
  Off Linux, the `hubgeom` boot and spawn checks return before reading it,
  but `AreaOn` still reads it for a hub with an area file, and there the read fails once the hub holds a board config directory.
  A failed read counts as on for `IsAreaHub`.
- An area that runs is not dropped by a change of the switch.
  The hub keeps its guard until `lym area stop`, so a process of the area cannot lift the guard by writing the switch.

## To check by hand

- Existing area hubs lose their area silently on this change: the switch is off by default,
  so a hub with an area file runs with no area until its operator sets `area.enabled`.
  No reinterpretation turns the switch on for a hub that has an area file.
- `lym beam start` does not boot its hub through the supervisor when the switch is on;
  confirm that on a hub with an area, since the supervisor boot lives in the server boot reed is told.
- Nothing ran an end-to-end start of an area hub with the switch on and then off on a real Linux 7.1 host.

## Merge danger

**Door:** two-way
**Blast radius:** area
