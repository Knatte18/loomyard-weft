# Warn gate calls of the packages the hub's farm machine lacks

A gate call in a hub whose farm is enabled but has no listen address pairs the hub in the background.
When that pairing finds the farm machine trusts this machine's key but lacks one of the hub's packages,
the line asking for the setup script to run again went only to `.lym/farm/join.log`, so the operator might never see it.

`lym gate farm pair` now records the outcome of its package probe in a lacking-package notice, `.lym/farm/lacking.json` in the hub's farm directory.
The notice holds the farm machine's SSH destination, the setup script's path and the lacking packages.
A pairing whose probe finds nothing lacking writes an empty list, which clears the warning.
While the notice names a package, every gate call that may send tier runs to the farm prints one line to stderr.
The line names the packages, the farm machine and the setup script, and gives the way forward:
run the setup script on the farm machine, then `lym gate farm pair`, which clears the warning.

## Design decisions

- **Only a probe that answered writes the notice.**
  A farm machine that does not answer or refuses the key leaves the notice as it was:
  the probe learned nothing about its packages, and pair already asks for the setup script in that case.
- **The notice clears only through a pairing.**
  Once a hub is paired, no background pairing runs again, so the operator's `lym gate farm pair` after the setup script is what re-probes.
  The warning names that step.
- **A call placed on this machine alone prints nothing.**
  A call whose host is `local` never asks the farm, so it gets no warning.
- **A failed write of the notice is logged, not refused.**
  The notice is a cache; pair's own output still names the lacking packages.
  A notice that cannot be read likewise prints nothing.
- The notice is a JSON record written and read through `internal/state`.
  Its one writer and one reader are in `internal/gatecli/farmlacking.go`; `PATTERN-sole-parsers` lists them.
  The file name is the constant `lymdirs.FarmLackingName`.

## Tests

- `TestFarmLackingWarning` (tier0) covers the write, the warning line exactly, the clear and an unreadable notice.
- `TestFarmPair` now checks that a pairing with `tmux` lacking leaves a warning naming it and the setup script,
  and that the next pairing with every package held clears it.

## Merge danger

**Door:** two-way
**Blast radius:** farm
