```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced what calls, reads, asserts or describes it, and checked whether the diff leaves any of that wrong.

**Per-change set**

1. **`farmwire.TierCommand.Env` and `ProtocolVersion` 8**
   - Readers: `internal/farmserve/runner.go:150-156`, which is covered. The only writer is `internal/gatecli/farmattempt.go`, also covered.
   - Field-name pin: `TestDecodePairing` (`internal/farmwire/pairing_test.go:188`), updated.
   - Docs: the `farmserve` package doc (`internal/farmserve/doc.go:250`) and the `runRequest` doc (`runner.go:98`) are updated.
   - No doc or test names version 7; grep found nothing.
   - All covered.
2. **Signatures of `farmRunRequest` and `runFarmAttempt` (new `build` parameter)**
   - Callers: `farmroute.go:251` and `farmroute.go:288`.
   - Tests: `farmattempt_test.go:59,95,104,115` and `farmattempt_integration_linux_test.go:329`.
   - All covered.
3. **`farmBar` no longer bars `shared_build`, but bars `buildOnly`**
   - Tests: `TestFarmBar` (row changed, new subtest) and `farmrun_integration_linux_test.go` (tier5 moved), both covered.
   - Doc comments: `farmroute.go:124` and `gatecli/doc.go:508` are covered.
   - `tierSharedBuildLeaf` was removed; grep finds no remaining user.
   - `docs/gate-farm.md:142-143`, which lists the tiers that stay on the hub's machine, does not name the new build-only rule. Not covered (F3).
4. **A farm run's commands and record now include the build: its `Command`, `WallSec` and timeout**
   - `gateslot/chooser.go:205-247`, `newRunHistory` and `hostFigure`: not covered (F1).
   - `detachwait.go:123` (`record.Command == ""`): unaffected.
   - `gatecli/doc.go:632-634`, the `wait`/`wall` passage of the summary line: not covered (F4).
   - `lym gate report` `build_runs`/`build_seconds` (`doc.go:265`): the new `doc.go` paragraph says a farm build writes no build record. Covered.
5. **The shared build now also runs on the farm, once per farm run and not only once per call**
   - `docs/dotnet-hub.md`, `docs/overview.md`, the `gatecli` doc, and the research preamble and index are covered.
   - `pattern/PATTERN-gate-slot.md:25` is not covered (F2).
   - `internal/gateslot/template.yaml:17` (`shared_build` "runs the hub's gate.build step first, once per call") is not covered (F2).
6. **`rerunAfterFarm` runs the build first; `buildsFirst` is now shared with `run.go`**
   - Callers: `runFarm` only. The doc comment (`farmroute.go:356`) and `gatecli/doc.go:274` are covered.
7. **Commit messages and trailers**
   - There is no `Pattern-Departure`, `Root-Cause` or `Loosened-Check` trailer, and none is needed.
   - The removed "shared build" stay-local row is replaced by a positive assertion in the same test, so it is no loosened check.
   - The directive declares no PATTERN changes, so there is nothing to land.

**Findings**

- **F1.** Severity: MEDIUM. Class: design. Location: `internal/gatecli/farmattempt.go:425-494` and `internal/gatecli/farmroute.go:298-303`.
  - Placement now compares unlike figures. A farm run's record `WallSec` includes the build, while a local tier record's `WallSec` excludes it: the local build writes a separate record with `Build: true`.
  - `newRunHistory` skips `Build` records, and `hostFigure` takes the median wall per host. So the farm's expected time carries a build the local figure lacks, and the choice leans to this machine.
  - A host with no history takes the other host's figure. A farm with no history therefore borrows the local wall, which has no build in it, and is underestimated.
  - Nothing in the diff adjusts this or names it.
  - Evidence: `internal/gateslot/chooser.go:205-247`, `internal/gatecli/build.go:81-83`, `internal/gatecli/tierrun.go:464`.
- **F2.** Severity: MEDIUM. Class: consistency. Location: `pattern/PATTERN-gate-slot.md:25` and `internal/gateslot/template.yaml:17`.
  - Both still say the shared build runs once per `lym gate test` call, inside the first opted-in tier's slots.
  - Under the diff, each `shared_build` farm run builds again on the farm, so "once per call" is no longer true.
  - Neither the rule background nor the config template that users read was updated.
  - Evidence: `pattern/PATTERN-gate-slot.md:25`, `internal/gateslot/template.yaml:17`, and `docs/dotnet-hub.md:108-109` as changed.
- **F3.** Severity: LOW. Class: consistency. Location: `docs/gate-farm.md:142-143`.
  - The farm guide lists the tiers that stay on the hub's machine: a `farm: false` tier, and a TRX or multi-invocation vstest tier.
  - It does not name the new rule that a `shared_build` run of the build alone stays local.
  - It also does not say that a `shared_build` tier run on the farm builds there first; only `docs/dotnet-hub.md` says so.
  - Evidence: `docs/gate-farm.md:139-143`.
- **F4.** Severity: LOW. Class: consistency. Location: `internal/gatecli/doc.go:632-634`.
  - The summary-line passage says work done in the held slots before the tier's command, "such as the shared build", is part of neither `wait` nor `wall`.
  - For a farm run, the build is part of the run's `wall` (the record's `WallSec` and the summary line).
  - The new paragraph at `doc.go:268-274` does not qualify this passage.
  - Evidence: `internal/gatecli/doc.go:632-634`, `internal/gatecli/farmattempt.go:491-494`, `internal/gatecli/tierrun.go:464`.

No throwaway repository was created.

**Tool calls**

1. Grep for stale stay-local phrases and protocol-version mentions, plus farm docs and callers of the changed signatures: the context had no repo-wide search for these.
2. Grep of `docs/gate-farm.md` and `farmwire` docs for build and command env text: these files were not in the context.
3. Grep of `docs/gate-farm.md` lines on staying local, and the `farmserve`/`farmwire` env docs: needed to locate the routing list.
4. Read of `docs/gate-farm.md:125-149`: the list of stay-local rules, not in the context.
5. `sed` of `gatecli/doc.go:620-640`, `PATTERN-gate-slot.md:15-35`, and grep of run-record `Command` readers: the wall/wait doc, the rule text and the record consumers were not in the context.
6. `sed` of `internal/gateslot/chooser.go:180-250`: the placement history consumer of `WallSec`, not in the context.
