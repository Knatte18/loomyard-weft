```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The decision record has no `Added after Discussion` entries. The board entry's `## Goal` gives three points:
- **G1:** pair once per machine, and every hub on it uses that pairing. Today the key is kept per hub (`Keys[hubPath]`), so a hub on a paired machine counts as unpaired until it runs pair itself.
- **G2:** a hub adds only the packages its own gate needs, on its first gate call or through a verb of its own.
- **G3:** the setup script installs the union of those packages.

**Changes and what each traces to:**
- **C1, the record shape** (`farmmachine.go`):
  - `farmMachine` gains `SSH` and `Key`, and `Keys` becomes legacy-only.
  - `machineSetupKeys` authorizes the machine key plus the legacy keys.
  - `writeFarmMachineSetup` takes a `destination`, writes `SSH` and `Key`, and drops `Keys`.
  - The `updateFarmMachine` doc and the `Keys` map init change with it.
  - Traces to G1.
- **C2, the machine's destination:**
  - `pairedFarmDestination` (`farmmachine.go:147`).
  - `runFarmPair` takes the recorded destination when `--ssh` and `gate.farm.ssh` are both empty, and the state-dir lookup moved earlier (`pair.go:200-209`).
  - The old empty-SSH refusal is removed, and `writeFarmMachineSetup` is now passed `cfg.Farm.SSH`.
  - Traces to G1 and to the "verb of its own" part of G2.
- **C3, background join on a gate call:**
  - `farmcore.MayJoinFarm`, `JoinFacts`, `JoinDue` and `JoinRetry` (`listener.go:32-54`).
  - `joinFarmInBackground` (`farmssh.go`).
  - `lymdirs.FarmJoinStampName` and `FarmJoinLogName`.
  - The `else if MayJoinFarm` branch in `run.go:234`.
  - Traces to the "on its first gate" part of G2.
- **C4, paired-hub lookups** (`farmthrottle.go`): `listsHub` and `requestPairedBarRefreshes` now read `Packages` instead of `Keys`. Forced by C1, because pairings no longer write `Keys`.
- **C5, shared helpers** (`farmssh.go`): `startDetachedFarmVerb`, `stampTime` and `touchStamp` are pulled out of `startFarmInBackground`. Forced by C3, which needs the same detached-spawn and stamp logic.
- **C6, docs:**
  - `farmcore/doc.go`.
  - The `listener.go` and `farmssh.go` headers.
  - The `farmStartLogCap` doc.
  - The `farmmachine.go` header and docs.
  - The `lymdirs` record-name doc.
  - The `gatecli/doc.go` and `farmdoc.go` paragraphs.
  - Forced by C1–C3.
- **C7, the trimmed `pair` help text** (`pair.go:88-105`):
  - The cap is `maxLongBytes = 2000` (`cmd/lym/clitree_test.go:169`), and its failure message says to "move the long page into the package doc".
  - Commits `119af2a2` and `290b30fb` did that: the toolchain note moved into `farmdoc.go`, and the other dropped lines were already covered there.
  - Forced by C2, whose new help lines push the text over the cap.
- **C8, tests:**
  - `listener_test.go`: the merged start/join table and `TestJoinDue`.
  - `farm_test.go`: the `TestWriteFarmMachineSetup` updates.
  - `pair_integration_linux_test.go`: the no-destination refusal.
  - `farmrun_integration_linux_test.go`: the join stamp dated ahead.
  - Forced by C1–C3.

**Decisions and the changes that build them:**
- **G1:** C1, C2, with C3 covering hubs that never run pair themselves; C4 forced.
- **G2:** C3 (first gate call) and C2 (`lym gate farm pair` with no `--ssh`). The packages come from the hub's own `farmSetupPackages(cfg)`.
- **G3:** already met at the review base. `machineSetupPackages` installs every recorded hub's packages, and C1 keeps `Packages` per hub, so the union holds.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has changes that build it. No commit carries a `Pattern-Departure:` trailer, and none was needed.

Throwaway repositories created: none.

Tool calls:
1. `grep` for the help Long-length cap in `internal/clihelp` and `cmd/lym`, to check whether the cap forced the trimmed `pair` help. My context did not hold the cap.
