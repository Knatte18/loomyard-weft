```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F1 and F2).

**Findings**

- **LOW:** the doc comment of `TestCheck_PrintsTheUnexpectedCell` and the header of `internal/driftcli/check_integration_test.go` don't match the F2 change.
  - The F2 proposal restored the `findings` assertion but asked for no comment update.
  - The doc comment still says the verb "prints the changed cell with its case, old value and new value". The header says "the current capture the verb takes and the unexpected cell it prints".
  - Neither mentions the printed findings, which the test now asserts and which the updated `_lym/landing/summary.md` names.

Neither proposal is wrong or breaks anything else:

- **F1:** the refusal check can't fail on a legitimate refusal in this subtest, as far as the code I read shows.
  - `awaitStart` returns `startRecorded` only when `rec.Pid == child.pid`, so a record already failed reaches the `FailedCaptureError` branch.
  - The fixer's added success-side check (`env.OK` with state `failed`) can't fire on correct code for the same reason. A queued start prints `queued`.
  - Both checks run only when the race goes that way. That limit is inherent in the proposal.
- **F2:** the three fragments are what `describeCell` produces for the one changed cell, and they're deterministic.

**Tool calls**

- `grep -A45 "^func awaitStart" internal/driftengine/spawn.go`: my context showed `StartCapture` but not how it matches the record to the child.
