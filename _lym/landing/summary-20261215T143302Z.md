# Pair without --ssh when the farm machine record keeps no destination

`gate farm pair` with no `--ssh` and an empty `gate.farm.ssh` takes the destination of the one farm machine this machine is paired with.
It read that destination only from the `ssh` field of the farm machine's `machine.json`.
A record written before that field existed has none, so the verb refused with "no farm machine this machine is paired with records its SSH destination",
although the record listed paired hubs and its directory, `farm-machines/<host>-<port>`, names the farm machine.
The same refusal kept a hub's first gate call from starting the background pairing.

## What changed

- `pairedFarmDestination` in `internal/gatecli/farmmachine.go` takes the record's `ssh` field and, when it is empty, the destination the directory name carries:
  `ssh://lymfarm@<host>:<port>`, the farm user being the only account a pairing accepts.
- A directory name whose host had characters replaced, such as an IPv6 address, cannot be read back and still names no destination.
- The rest of the selection is unchanged: a record counts only while it lists a paired hub whose path exists, and two such records still refuse.
- Each pairing already writes the `ssh` field, so a record gains it at its next pairing; no migration is needed.

## Design decisions

- The fallback reads the directory name only when the record keeps no destination, so a destination a pairing recorded, such as an SSH config alias, always wins.
- The host part is accepted only when it consists of letters, digits, dots and dashes, the characters the directory name keeps unchanged; anything else is treated as unreadable rather than guessed.

## Tests

`TestWriteFarmMachineSetup` gains two cases:
a record with no `ssh` field in `100.106.191.82-2222` yields `ssh://lymfarm@100.106.191.82:2222`, which fails before the fix,
and the same record in `fe80__1-2222` still refuses.

## Merge danger

**Door:** two-way
**Blast radius:** farm
