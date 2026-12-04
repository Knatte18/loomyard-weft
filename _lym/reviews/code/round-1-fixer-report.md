---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed order put the call-env values after the build's own entries, which lets them override a build env that sets the same name; a local build lets the build's env win, so the call-env values go before the build's own entries. Names in farmDroppedEnv are also skipped, so a build gets no session-bus variable."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer-report, round 1

F3 is a `decision`-class finding held by the parent; it is neither fixed nor reported here.

## Changes

- F11 (`internal/gatecli/farmroute.go`): `rerunAfterFarm` prints "the local rerun of tierN did not run, since the build failed; see <log>" when its local build fails; `reportBlocked` still writes the record.
- F1 (`internal/gatecli/farmroute_integration_linux_test.go`): two rows of `TestRunFarmFallsBackAndRerunsLocally` give the tier `shared_build` and a hub build that acts only in the prime worktree, which the farm's tree is not.
  One row asserts the build's marker file exists and a build record precedes the rerun record; the other has the local build fail and asserts the tier's record is blocked by the build's log and no local attempt ran.
  Red-checked: with the local build call in `rerunAfterFarm` disabled (`if false && …`), `lym gate test --tier 1 ./internal/gatecli -- -run TestRunFarmFallsBackAndRerunsLocally` ran and failed both new rows (the marker row at the `ReadRunRecords` count, the blocked row at "local attempts = 1; want 0"); restored, the run passed, and `git diff` was empty.
- F10 (`internal/gatecli/farmroute_test.go`): `TestFarmBar` has a `buildOnly` field, the build-only case is a row, and the separate `t.Run` is gone.
  Not red-checked: the row moves an existing case, whose assertion is unchanged.
- F4 (`internal/gatecli/farmattempt.go`, `farmattempt_test.go`): the farm build's env is the call's own value of each variable the tier's env sets and of `GOFLAGS`, then the build's own env.
  `TestFarmRunRequest`'s with-a-build assertion now expects `SHADOW=b` before `OUT`.
  Red-checked: with `callEnvEntries(nil, names)` in place of `callEnvEntries(env, names)`, `TestFarmRunRequest` ran and failed on that assertion; restored, `git diff` was empty.
  The gap (a name the call env lacks cannot be unset) is named in the `farmRunRequest` doc comment and the farm paragraph of `internal/gatecli/doc.go`.
- F5, F6, F9 (`internal/gatecli/doc.go`): the farm build paragraph states that a farm build's timeout and crash read as the tier's, and that a `shared_build` tier's farm records count the build in their wall while its local records do not; the summary-line passage says a farm run's wall holds its build.
  F5 took the documentation alternative, since the farm result carries no index of the command that ended the run.
- F7: `internal/gateslot/template.yaml` (the `shared_build` text and the `build` key's own comment), `pattern/PATTERN-gate-slot.md`, `internal/gatecli/doc.go` (the opening of the build step section) and `docs/dotnet-hub.md` (the `shared_build` paragraph, plus its farm paragraph's env, wall, timeout and crash text) say the build runs again as the first command of each farm run.
- F8 (`docs/gate-farm.md`): a line says a `shared_build` tier's run goes to the farm and builds there first, and a run of the build alone stays on the hub's machine.
- F2 (`_lym/landing/summary.md`): `**Door:**` reads `one-way`; `lym loom validate-description` answered ok.
  The file sits under `_lym`, so it is not committed.

## Self-check

- fix-code-correctness, LOW: the build's env entries skip the `farmDroppedEnv` filter; fixed, names in `farmDroppedEnv` are skipped.
- fix-consistency, LOW: `docs/dotnet-hub.md` farm paragraph still said the build runs with its `env` only; fixed.
- fix-consistency, LOW: `internal/gatecli/doc.go` and `docs/dotnet-hub.md` still said "once per call"; fixed.
- fix-proposal, LOW: siblings of the F7 text (`template.yaml:54`, `doc.go:252`, `docs/dotnet-hub.md:68`) still said "once per call"; fixed with the item above; `docs/overview.md:1093` already says the build runs again on the farm.
- fix-affected-set, LOW: `template.yaml:54` stale; fixed.
- fix-affected-set, LOW: `docs/dotnet-hub.md:68` stale; fixed.
- All four forks returned reports.

## Disputed

None.

## Deferred

None.

## Rulings

None.
