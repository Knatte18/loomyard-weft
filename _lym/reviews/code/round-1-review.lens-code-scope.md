```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the decision record and each goal point to the changes that build it.

**Decisions (decision record alone; the record has no `Added after Discussion` entries):**
- **G1:** the shortage classifier treats `NU1301` and the other NuGet restore errors as a restore failure, not a resource shortage.
- **G2:** such a failure is reported as a restore failure, without a rerun.
- **G3:** the classifier's tests gain a row for `NU1301` with that text.

**Per change:**
- **C1** — `internal/gatecli/restoreerror.go` (new), with `nugetRestoreErrors` and `nugetRestoreError`: the matcher for NU1301 and the other restore errors. Traces to G1.
- **C2** — `internal/gatecli/tierrun.go:640`: `failedOnShortage` returns no marker when the log holds a restore error, and its doc comment says so. This stops the local retry (`retryTier`, `tierrun.go:680`) and the farm rerun (`farmRerunCause`, `farmroute.go:303`). Traces to G1 and G2.
- **C3** — `run.go:301-302` and `run.go:819` add the `runEnd.restoreError` field and set it in `report`; `closing.go:160-172` adds the restore-failure case to `failedRunLabel`, which needs the new `beamsetting` import. Traces to G2 ("reports it as such").
- **C4** — the `doc.go:78` line on rerun cases. Forced by C2, because the package doc's description of the shortage rerun would otherwise be stale.
- **C5:**
  - The `TestRetryTier` row `NuGetRestoreErrorIsNotAShortage` traces to G3.
  - The new `TestFarmRerunCause` row traces to G3 and to C2's farm route.
  - The `TestFailedRunLabel` row `NuGetRestoreError` is forced by C3.

**Per decision:**
- **G1:** C1 and C2.
- **G2:** C2 (no rerun) and C3 (reported as a restore failure).
- **G3:** the C5 rows in `TestRetryTier` and `TestFarmRerunCause`, both with a `NU1301` log that also holds the shortage words.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it. Code outside the decision record is limited to the label's way-forward text (`--host local`, `dotnet restore`) in `closing.go:171-172`, which is part of the reporting G2 asks for.

No tool calls made; no throwaway repositories created.
