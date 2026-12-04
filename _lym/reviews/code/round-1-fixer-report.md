---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1.** `TestFarmListenerLifeCycle` now runs one `lym gate test --host farm` call over two `shared_build` tiers (tier8, tier9),
  inside `replaceTheListenerAfterItsActiveRun`.
  The build and tiers are declared before `startFarm`, and the call runs right after it, where the farm is connected.
  It asserts the build's output appears once in the call's output.
  It asserts the reuse line in tier9's log, which is where that line is written.
  Red-checked on tier1 with `farmBuild` keyed per tier: the test failed with the build's output twice and no reuse line in tier9's log.
- **F2.** The row `a later run of the call's build starts from the tree the first one kept` first runs a failing build under `failed-call`, then a passing one under the same key.
  Red-checked on tier1 with the `ExitCode == 0` condition removed from `gaterun.RunAttempt`'s `FirstPassed` call: the row failed at `run after a failed build`.
- **F3.** `internal/gatecli/doc.go` and `docs/dotnet-hub.md` state the per-machine, tier `env` and run directory bounds.
  The listener holds one farm at a time (`internal/farmlisten/accept.go`, `hold`), so a call reaches two farm machines only when the held farm changes during it.
- **F4.** `runSession.keepBuild` uses `os.Lstat` and keeps only a directory.
- **F5.** `buildStore.layOut` logs a failed copy and returns `(false, nil)` when the tree empties, and an error only when it does not.
  A failed stat of the kept build is logged and returns `(false, nil)` too, since the tree is untouched.
  `layOutTree` returns that error, so the run ends before its runner.
  `internal/farmserve/doc.go` and the change description say the same.
- **F6.** `docs/gate-farm.md` says the call's first farm run builds and that a kept build counts toward the cache bound.
- **F7.** The failure message in `internal/farmlisten/socket_test.go` names protocol 9.

The change description gained the F1, F2 and F5 behaviour and `docs/gate-farm.md`; `lym loom validate-description` passes.

## Verification

- tier1 over `internal/gatecli`, `internal/farmserve` and `internal/farmlisten`, filtered to the farm life cycle, attempt, build store, build key, socket and trim tests: 45 passed, 0 failed, on the farm.
- tier0 over the same packages: 1067 passed, 0 failed, 94 skipped.
- tier0 over `internal/gatecli` after the self-check's comment and doc edits: 838 passed, 0 failed, 66 skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the change description's docs list omits `docs/gate-farm.md`: fixed.
- fix-consistency, LOW, the F3 bounds leave out that the build's `env` overrides the tier's: fixed.
- fix-consistency, LOW, the added "too" in `docs/gate-farm.md` reads against the sentence before it: fixed.
- fix-proposal: no findings; its aside on the same "too" is covered above.
- fix-affected-set, LOW, the new bounds in `internal/gatecli/doc.go` split "A build that fails there" from what "there" meant: fixed by moving the bounds below the failure sentences.

## Disputed

## Deferred

## Rulings
