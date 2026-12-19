```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims, checking each fact the fix asserts about the code at HEAD.

1. **MEDIUM. Decision record, D2, the attach disposition bullet:** "`dispositionCandidate` and `leftoverThenAgeVerdict` (`attach.go`) take their facts as values already."
   - The code disproves this. Both functions call `allOutputFilesExist(spec.OutputFiles)`, which stats files on disk: `attach.go:532` in `dispositionCandidate` and `attach.go:595` in `leftoverThenAgeVerdict`.
   - The "folds only" verdict still holds, because that stat is an audited file-contract call site. `completionsignal_enforcement_test.go:197` lists both functions as audited call sites, and each has a count of 1.
   - Only the stated reason is wrong: they take every fact as a value except the output-file check.

2. **LOW. Same bullet:** "the completion-signal scan audits every return of both."
   - The scan counts only returns that carry a negative-verdict marker, plus the `allOutputFilesExist` calls.
   - The `verdictAttachable` returns at `attach.go:533`, `:539` and `:545` carry no marker in `negativeVerdictMarkers`, so the scan does not audit them.
   - It would be accurate to say the scan audits their negative-verdict returns and their output-file checks.

These claims hold against the code:
- `expiredTurnEnd` returns only `""`, `OutcomeDone` and a held turn end, and makes one `allOutputFilesExist` call.
- `evaluateGate` has no `Errorf` and no marker.
- `switchAccountAtLimit` has no `Errorf`.
- `handleGatedBoundary` has one counted `Errorf` return; its second `Errorf` is an assignment, not a return.
- `TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands` has the rows FlagStands, AnotherStrandsFlag, EmptyName and UnsetName.
- `latestReading`, `newestTurnEndError` and `readTurnLimit` take byte slices.
- `sliceBreach` exists in both engines' `batchingnudge.go`.
- `Run.startRetryable` and `Runner.pausedTarget` have the receivers the record names.

Tool calls beyond the inherited context:
- One Bash grep over `wait.go`, `accountrelaunch.go`, `attach.go`, `completionsignal_enforcement_test.go`, `hookcmd_integration_test.go`, `usage.go`, `activity.go` and both `batchingnudge.go` files. It checked the return sites, audited sets, row names and signatures the new D2 text names; my context held only the subagents' summaries of them.
- One Bash read of the audited-call-site comment in `completionsignal_enforcement_test.go:196-214` and the row names in `hookcmd_integration_test.go`, which the first call's patterns missed.

I created no throwaway repositories.
