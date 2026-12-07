```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the crash-report diff. For each changed signature, output, key and behaviour I listed what reads or asserts it and checked whether the diff keeps it right.

**Per change, the set I found:**

- **`serverToolchain.settings(temp, root, toolchain)` gains `temp`**:
  - The interface doc (`language.go:26-27`) is covered.
  - All three implementations (`dotnet.go`, `golang.go`, `python.go`) are covered.
  - The one caller, `language.runSettings` (`language.go:138`), is covered; no other caller exists.
  - `TestRunSettings` calls the method through `runSettings` and is unaffected.
- **`serverToolchain.crashReportPattern()` is new**:
  - All three implementations are covered.
  - The one caller, `runRequest` in `runner.go`, is covered.
  - The every-kind registry check (`language_test.go:59`) is unaffected.
  - The `farmserve` package doc (`doc.go:153-154`) is covered.
- **The .NET run settings (`DOTNET_Dbg*`, `DOTNET_EnableCrashReport*`)**:
  - `TestRunSettings` adds the row (covered).
  - The `farmserve` doc at `doc.go:311` is covered.
  - The dotnet row in `internal/langtable/languages.yaml` sets no clashing `DOTNET_Dbg*` or `DOTNET_EnableCrashReport*` key (checked, covered).
- **`farmwire.RunResult.CrashReports` (`crash_reports`)**:
  - The field-name pin `pairing_test.go:205` is covered.
  - The `farmwire` doc (`doc.go:79`) is covered.
  - The one reader, `gatecli` `runFarmAttempt`, is covered.
  - `RunResult{...}` literals elsewhere name fields, so they compile unchanged (covered).
- **`farmwire.ProtocolVersion` goes from 10 to 11**:
  - `messages.go` is updated.
  - Tests that use the constant symbolically (`serve_test.go`, `run_test.go`, `update_test.go`, `provision_frames_test.go`, `gatecli/farm_test.go`) are covered.
  - **Not covered:** two `farmlisten` tests hard-code `"protocol 10"`; finding 1.
- **The run's output carries a copied report block**:
  - The `gatecli` output counters (`lineReader`, `goJSONCounter.handle`, `vstestCounter`) pass non-event lines through, so they are unaffected.
  - The gate's runner-crash rerun (`retryTier`) keeps the first attempt's log through `recordFirst`, so the copy survives a rerun.
  - The `gatecli` doc (`doc.go:82`) is covered.
- **New stderr, log and cause line in `runFarmAttempt`**: covered by the new row in `TestRunFarmAttemptJudgesOnTheCallersSide`.
- **Repository rules**:
  - PATTERN-language-table holds: the code sits behind the dotnet-sdk toolchain kind.
  - PATTERN-code-conventions holds: the dump prefix is one named constant.
  - PATTERN-gate-farm holds: only results and output travel back, and the rule bounds what goes to the farm.
- **Declared PATTERN changes:** the directive declares none, so nothing to land.
- **Commit messages:** neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
  - No loosened check exists in the range.
  - The record asks for diagnostics, not a bug fix, so no `Root-Cause:` trailer is required.

**Findings:**

1. BLOCKING · consistency · `internal/farmwire/messages.go:6`: moving `ProtocolVersion` to 11 leaves two `farmlisten` tests that pin the literal `protocol 10` in refusal text; both now fail.
   - `internal/farmlisten/relay_test.go:43` (`TestLeaseOfAFarmOfAnotherProtocolIsRefused`) wants `"this listener protocol 10"`.
     `relay.go:121-123` now renders `"this listener protocol 11"`.
   - `internal/farmlisten/socket_test.go:95` (`ALeaseOfAnotherProtocolIsRefused`) wants `"protocol 10"`.
     `socket.go:167-168` now renders `"the farm listener protocol 11"`.
   - The previous bump, commit `01a05af50`, updated these same literals; this diff does not.
   - The fix is to change both to 11, or better to render them from `farmwire.ProtocolVersion`.
   - The rubric leaves failing tests to the verify gate, but `farmlisten` has no file in the diff, so a scoped gate may not have run it. The handler should confirm whether the gate covered `farmlisten`.

Outside my lens: under a protocol mismatch, a deployed farm refuses leases until `lym gate farm pair` runs from the prime (`relay.go:122`). That bears on the Merge danger door, which the handler reviews.

Tool calls:
1. Grepped for `serverToolchain`, `settings` and `crashReportPattern` callers, `ProtocolVersion` and `protocol 10` references, `RunResult{` tests and the PATTERN-gate-farm text, to find the callers and asserters the manifest lacked.
2. Read `farmlisten/relay_test.go:25-50`, `socket_test.go:70-100` and their git history, to confirm the hard-coded `protocol 10` assertions.
3. Grepped `PATTERN-gate-farm.md` and the package docs for the crash-report text, and read the refusal format at `farmlisten/relay.go:115-126` and `socket.go:160-170`, to confirm the rendered message.

I created no throwaway repository.
