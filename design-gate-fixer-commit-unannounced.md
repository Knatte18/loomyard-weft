# Gate calls: announce the fixer commit, report send figures, and treat a vet crash as no verdict

`gate-fixer-commit-unannounced` · Task · bug, enhancement, gate, farm, stencil · draft

Depends on: [`farm-disk-storage`](design-farm-disk-storage.md), [`farm-no-verdict-wait`](design-farm-no-verdict-wait.md)

Three faults of `lym gate test`, each checked against `main` at `744b87345`.
Imported from issues [#557](https://github.com/Knatte18/loomyard/issues/557), [#564](https://github.com/Knatte18/loomyard/issues/564) and [#565](https://github.com/Knatte18/loomyard/issues/565).

## The cold fixer commits unannounced (#557)

`lym gate test --gate card` answered with a cold fixer's reply, and the fixer had committed on the calling agent's branch.
Neither the spawn prompt nor the gate's help says that the gate may run a fixer that commits, so the agent read the "Cold fixer reply" section as text to distrust.
The agent also expected the fixer's subject to be the card's subject with ` (fix)`; `gatefix-fragment-commit-subject.md` says `fix: <summary>`.

To do:

- State in the gate's help and in the spawn prompt that the gate may run a fixer that commits.
- Document the fixer's commit subject where the caller reads it, or make it follow the card's subject with ` (fix)`.

## No verb reports a gate call's send figures (#564)

A run asked to report each gate call's send time and packages sent could not: the figures stand only in the run records, which a run may not read.
`gateslot`'s run record holds `transfer_seconds` and `sent_dependencies`, and `internal/gatecli/report.go` reports neither.

To do: report both per tier run, through `lym gate report` or the gate's own output.

## A `go vet` crash on a farm machine fails the call (#565)

`go vet` crashed with `fatal error: fault`, a SIGSEGV in `go/types.(*PkgName).Pkg`, while checking a package the change did not touch; the next run passed.
`toolchainCrash` in `internal/gatecli/farmattempt.go` matches only compiler, linker and assembler frames.

To do: recognise a crash of the vet tool, so that it is re-run once and reported with the machine's name, as a compiler crash is.
A test binary's own fault in `go/types` must still fail.
