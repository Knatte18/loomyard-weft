```yaml
lens: code-tests
outcome: reported
```

I own the code-tests lens: for each critical behaviour the diff adds, find the test that would fail if it broke, and check the new tests for narrowness.

**Per critical behaviour, the test that pins it**

1. **`run()` routes a tenter invocation past `clihelp.RunRoot`: no JSON envelope, tenter's own line, status 125, a root flag before the mount included.**
   Pinned by `TestTenterMount_RunsAsTentersOwnBinary` (`cmd/lym/tentermount_test.go:147-173`).
   Its rows `NoVerb` and `UnknownVerbAfterARootFlag` would fail if the `Find` routing at `cmd/lym/main.go:108` or `runTenterMount` broke.
2. **The root `PersistentPreRunE` returns at once for the subtree (`cmd/lym/main.go:318-320`).** No test pins it.
   - Under `go test`, the in-process test cannot see the early return.
     `testing.Testing()` gates every step of the hook except `checkAreaHub`, `-v` handling and `UseReadableOutput`.
     `seedStencils` also returns under test (`cmd/lym/stencilseed.go:41`).
     A cwd that is no area hub passes `checkAreaHub`, and tenter's commands carry no audience annotation.
     So deleting lines 318-320 leaves `TestTenterMount_RunsAsTentersOwnBinary` green.
   - The early return is what keeps lym's area refusal and hub-side setup out of `lym tenter`.
     That covers tenter's hidden role processes, which run before the restriction.
3. **The hidden roles reach tenter unparsed through lym's `main` → `run` → `newRoot` re-exec.** No lym-side test pins it.
   This is not critical under the rubric: a break fails `lym tenter run` closed and loses no data.
   A row would also need a real namespace start, because the roles write to inherited descriptors 3 and up.
   No finding.
4. **`areaContract` keeps `Outside.Network` at the open-network string (`internal/areacli/show.go:20-29`).** No test asserts the network string.
   `internal/areacli/area_test.go:828-839` checks only `Connect` and `Read`, and `internal/areacli/cli_test.go:287` only that a `"contract"` key exists.
   This is not critical under the rubric: it is a displayed statement that lands no wrong code and corrupts no record.
   No finding.
5. **`walkCommands` skips the mount (`cmd/lym/clitree_test.go:27`).** This is test support and no behaviour. No finding.

**Findings**

- **MEDIUM, `design`** — `cmd/lym/main.go:318`.
  No test would fail if the root hook stopped returning early for the tenter subtree.
  The new test cannot see it, because `testing.Testing()` gates the hook's other steps.
  - Evidence: `cmd/lym/main.go:316-383`, `cmd/lym/stencilseed.go:41`, `cmd/lym/tentermount_test.go:155-156`.
  - Fix: add a row to the existing area-hub refusal test, `cmd/lym/areahubrefusal_integration_test.go`, which already drives `lym` from under an area hub.
    The row runs `lym tenter` there and asserts tenter's own `no verb given` line and 125, not the area refusal.
    Without the early return, `checkAreaHub` refuses the invocation and `ExitStatus` turns its error into a silent 125.
  - It is MEDIUM at most, and it is critical only because the hook skip guards tenter's processes that run before the restriction.
- **LOW, `consistency`** — `cmd/lym/tentermount_test.go:147`.
  It is a new narrow test of the exit-status and no-envelope contract of `run()`.
  `cmd/lym/exitcode_test.go` already owns that contract; its header reads "asserts the exit-code contract for the lym cobra root via the run() seam".
  The two rows could live there as a mount case beside `TestExitCode_HelpPaths` instead of in a file of their own.
  - Evidence: `cmd/lym/exitcode_test.go:1-3`, `cmd/lym/exitcode_test.go:46-60`.
  - The assertion shapes differ: an exact stderr line and an empty stdout, against a substring and the absence of an envelope.
    So this stands only as a placement point; the handler may reject it.

I created no throwaway repository.

Tool calls:
1. `cmd/lym/exitcode_test.go` lines 1-60, the `cmd/lym` tests that call `run` and `t.Parallel`, and `seedStencils`. My context lacked the broad exit-code test and whether the hook's seeding step runs under test.
