```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each output and behaviour the diff changes, I found its callers, readers, tests, docs and rule documents and checked whether the diff leaves any of them wrong.

**Affected set, per change**

1. **`failedOnShortage` now ignores a log that holds a NuGet restore error** (`internal/gatecli/tierrun.go:636-643`).
   - `retryTier` (`tierrun.go:680`, `:710`): covered. It reads the marker as before, and the `TestRetryTier` row `NuGetRestoreErrorIsNotAShortage` pins one attempt.
   - `farmRerunCause` (`farmroute.go:303`): covered, with a new row in `TestFarmRerunCause`.
   - `rerunAfterFarm` (`farmroute.go:368`): covered. A rerun's shortage is cleared the same way, so the restore label shows instead.
   - `budgetRerunVoid` (`budget.go:298`): covered. A budget re-run that hit a restore error is still void, through a later case (`packageTimes == nil`), so no stale "resource shortage" reason is printed.
   - The existing tests that call `failedOnShortage` (`tierrun_test.go:381`, `:512`) still hold: those logs carry no NU code.
   - Package doc rerun rule (`doc.go:78`): updated in the diff.
   - The farm rerun paragraph (`doc.go:543`, "failed on a shortage") is still correct, since line 78 defines "shortage".
   - The `Rerun` field comment (`gateslot/runlog.go:149`) and the exit-code comments (`cli.go:47`, `:67`, `:178`) are still correct.
2. **New `runEnd.restoreError` and the restore branch of `failedRunLabel`** (`run.go:301`, `:819`; `closing.go:160-172`).
   - The one caller is `callFailures.addRun` (`closing.go:43`): covered.
   - `unjudgedRuns.add` (`closing.go:72-80`) files a restore failure under the default case, so it counts as `judged`. That matches how a non-rerun failure was handled before.
   - The `gateslot.FailedRunsPrefix` readers (`loomshed/verifygate.go:383`, `loomshed/verifybudget.go:104`) take the label as opaque text and parse nothing inside it, so the new label breaks no reader.
   - Test: a new `TestFailedRunLabel` row.
   - `doc.go` does not describe the other closing labels' wording either, so it needs no new text for this one.
3. **New file `restoreerror.go`**.
   - It has a file header.
   - `nugetRestoreError` is reached from production code (`tierrun.go`, `run.go`), so `PATTERN-test-only-code` holds.
   - No other Go file names an NU code outside the diff's own lines.
4. **File-length ratchet** (`cmd/lym/filelength_test.go:42`, `:44`): covered.
   - `doc.go` is at 1035 lines against its entry of 1035, and `tierrun.go` at 1138 against 1138, so neither grew.
   - `run.go` (980) and `closing.go` (175) are under the cap.
5. **Repository rules.**
   - `--host local` in the new label is built from the `hostFlag` constant and `beamsetting.GateHostLocal`, which fits `PATTERN-code-conventions`.
   - No config key is named, and no refusal, stencil or spec is touched.
   - The directive declares no PATTERN changes, so there are none to check as landed.
6. **Commit message.**
   - The `Root-Cause:` trailer names the matching in `failedOnShortage` with no restore-error exclusion, and the diff removes exactly that defect.
   - There is no `Pattern-Departure:` trailer.
   - The message's claims (no rerun; the closing line names the code and the restore as the way forward) match `closing.go:170-172`.

**Findings:** none.

**Tool calls**
1. A grep for shortage wording across the repo, plus line counts and the ratchet entries. My context had neither the docs beyond gatecli nor the ratchet file.
2. A grep for the ratchet and doc references to the changed files, plus the shortage comments in gateslot, cli and shedtransient. These are readers the manifest did not cover.
3. Reads of the `doc.go` farm rerun and failure-report paragraphs, the `Rerun` comment in `runlog.go`, and `unjudgedRuns`. These are what the new label feeds, one hop out.
4. A grep for closing-label wording in docs and specs, to check whether any rule document describes the labels.
5. A read of the `doc.go` rerun paragraph in full, plus a stencil grep. The manifest held only the diff hunk of that paragraph.
6. A grep for NU codes across `internal` and `cmd`, to find any other code or fixture that reads them.

I created no throwaway repositories.
