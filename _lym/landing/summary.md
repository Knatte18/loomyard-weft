# Let gate farm pair find a paired farm machine without --ssh

`lym gate farm pair` with `gate.farm.ssh` empty and no `--ssh` refused on a machine that was already paired,
because the paired farm machine's `machine.json` kept no SSH destination.
Only the record's directory name, such as `100.106.191.82-2222`, carried the host and port.
A second hub on a paired machine therefore needed `--ssh` although the verb's help promises it does not.

`pairedFarmDestination` in `internal/gatecli/farmmachine.go` now takes a record's destination from the record's `ssh` field when it holds one.
For a record written before the field was kept, it reads the destination from the directory name instead.
The record's `ssh` field is unchanged: the pairing still writes it, so a later pairing needs no fallback.
The detached join a gate call starts (`joinFarmInBackground`) calls the same function, so it now also fires for such a record.

The doc comments of `internal/gatecli/farmdoc.go`, `farmssh.go` and `internal/farmcore/listener.go` say a record "names" its destination rather than "keeps" it.

## Design decisions

- A directory name yields a destination only when its host is a host name or an IPv4 address (`farmMachineNamePattern`).
  A host with replaced characters, such as an IPv6 address (`fe80__1-2222`), cannot be read back, so such a record names none.
- The destination from a name logs in as the farm user `lymfarm`, as `ssh://lymfarm@<host>:<port>`.
- A record still counts only while it lists a paired hub whose path still exists.
  The refusal for no record, or several records, naming a destination is unchanged.

## Check by hand

- A destination read from a record's name uses this machine's ssh settings for that host and port.
  A record paired through an ssh alias loses the alias's settings.
  The pairing's probe names an untrusted key in that case, and `--ssh <alias>` restores the alias pairing.
  The name fallback applies only to records that keep no destination.
- The package doc of `internal/gatecli/farmdoc.go` and the comments of `farmmachine.go` still use "keeps" in places near the changed wording.
  Check that none claims a record always keeps its destination.
- Not run on a live farm: on a machine whose record lacks `ssh`, such as the one under `~/.local/state/lym/farm-machines/100.106.191.82-2222`,
  run `lym gate farm pair` on a second hub without `--ssh` and confirm it pairs.

## Tests

`TestWriteFarmMachineSetup` in `internal/gatecli/farm_test.go` covers a record without a destination whose name carries an IPv4 host and port,
and an IPv6-style name that names none and is refused.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
