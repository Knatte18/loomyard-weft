# Warn when a paired farm machine lacks the hub's packages

A background pairing with a farm machine that trusts the key but lacks some of the hub's packages still starts the farm.
Its line asking for the setup script to run again went only to `.lym/farm/join.log`, so the operator might never see it.

`lym gate farm pair` now records the lacking packages in `.lym/farm/lacking.json`.
Every `lym gate test` call that may send tier runs to the farm prints a line while the file names a package.
The line names the farm machine, the lacking packages and the setup script, and says to run the script and then `lym gate farm pair`.
A pairing that finds nothing lacking rewrites the file with no packages, which clears the warning.

## Design decisions

- `internal/gatecli/farmlacking.go` holds the notice: `recordFarmLacking` is its one writer and `farmLackingWarning` its one reader.
  `pattern/PATTERN-sole-parsers.md` lists both.
- The notice carries the farm machine's SSH destination.
  A notice of a farm machine other than the one the hub is paired with now warns of nothing, so re-pairing the hub elsewhere drops a stale warning.
- The notice is a cache of the last pairing, not a record.
  An unreadable file warns of nothing and is logged at debug level.
  A failed write is logged as a warning and does not fail the pairing.
- The warning prints only on the path that may send tier runs to the farm, before the farm listener starts.
  A call that runs every tier locally prints none.
- `originSlug` and `holdsParentLock` move unchanged from `run.go` to the new `runparentlock.go`.
  This takes the imports they needed out of `run.go` and has no effect on behavior.
- `docs/gate-farm.md`, the `farmdoc.go` package comment and the `pair` help text describe the notice and the warning.

## To check by hand

- `TestFarmLackingWarning` covers the warning's text, the clearing, a notice of another farm machine and an unreadable file.
  `TestFarmPair` covers record and clear through a real pairing.
  Neither ran against a live farm machine.
  Pair a hub with a farm machine that lacks a package, then run `lym gate test` with a tier that goes to the farm, and confirm the line appears.
  Run the setup script and `lym gate farm pair` again, and confirm the line is gone.

Closes nothing: no issue is tracked for this change.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
