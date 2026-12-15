```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the decision record's `## Goal`, then checked each goal point against the changes that build it.

**Per change**

- **C1** — `farmMachineNamePattern`, `nameDestination` and the `cmp.Or(record.SSH, nameDestination(machine))` fallback in `pairedFarmDestination` (`internal/gatecli/farmmachine.go:144-158`, `:181-184`). Traces to G3: read the destination from the directory name when the record lacks one.
- **C2** — `pairedFarmDestination` doc comment rewritten (`internal/gatecli/farmmachine.go:162-164`). Forced by C1: the old line said a record names a destination only while it keeps one, which C1 makes false.
- **C3** — `joinFarmInBackground` doc comment, "keeps" changed to "names" (`internal/gatecli/farmssh.go:710`). Forced by C1: the due check calls `pairedFarmDestination` (`farmssh.go:722`), which can now name a destination taken from the directory name.
- **C4** — the two older-record cases in `TestWriteFarmMachineSetup` (`internal/gatecli/farm_test.go:805-826`). Forced by C1: they are the test of the new fallback.
- **Import of `net`** (`farmmachine.go:15`). Forced by C1, which calls `net.JoinHostPort`.

**Per decision**

The decision record has no `Added after Discussion` entries, so the Goal's Idea and Seen are the whole answer key.

- **G1** — record the destination in `machine.json` at each pairing. No change in the diff builds it, and none is needed: `writeFarmMachineSetup` already sets `machine.SSH` on every pairing (`farmmachine.go:120`). `pair.go:288` passes it `cfg.Farm.SSH`, so a record without the field gains it at the hub's next pairing.
- **G2** — read the destination from the record. Built by existing code: `pairedFarmDestination` reads `record.SSH` (`farmmachine.go:175`, `:181`).
- **G3** — fall back to the directory name for a record that lacks the destination. Built by C1, with C2 to C4 following from it.
- **Outcome** — a second hub on a paired machine pairs without `--ssh`. Built by C1 through `pair.go:206-216`, which calls `pairedFarmDestination` when both `--ssh` and `gate.farm.ssh` are empty. The Seen case's directory `100.106.191.82-2222` now yields `ssh://lymfarm@100.106.191.82:2222`, which matches the `--ssh` that paired in the Seen.

**Findings:** none. Every change traces to G3 or is forced by C1, and every goal point is built, either by C1 or by code that already existed at the review base.

I made no tool calls and created no throwaway repository.
