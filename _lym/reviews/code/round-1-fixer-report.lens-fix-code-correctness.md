```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code correctness of the F1, F3 and F6 changes. One finding.

**Finding 1, LOW** (`landedWhilePreVerifying` in `finalize_preverify.go`, and its early return in `runFixer`): the overtaken path leaves the landing failure record on disk.
- The pre-verify gate failed, so the gate wrote a landing failure record.
- The `runFixer` early return skips the `fz.gate.clearFailure()` call that the fixed path makes at `finalize.go:1450`.
- `clearFailure` runs only after a passing gate (`finalize.go:1328`, `verifygate.go:96,396`), and no other caller exists in the package, so `landHeld` never clears it.
- The run therefore finishes Done with a record from a gate whose tree a batch has since landed.
- The new row asserts outcome, merges and sessions, but not the record, so nothing catches this. `requireLanded` checks that the record is gone, and this row doesn't use it.
- I did not verify whether anything outside `landingshed` consumes the record, so the severity could be higher.
- A fix would call `fz.gate.clearFailure()` before returning nil in the overtaken branch, and the row would assert `verifytree.ReadLandingFailure` finds none.

I traced these and found no defect:
- **F1 caller and loop safety:** the `lockHeld` guard keeps the new branch off the locked pass. After `again`, `mergeUnlocked` sees the landed entry at the unchanged head, and `preVerifyTip` skips the entry landed at that head. The loop cannot spin.
- **F1 stale field:** `preVerifyOvertaken` is reset right before `gateAndFix` and only read right after it, so no stale value is read.
- **F3 red-check:** the head check in `checkGate` fails the new row when broken, as the fixer showed.
- **F6:** a pre-verified first pass skips the gather wait, and the pre-verify tests configure no gather.

Tool calls:
1. Grepped `clearFailure` and related names in `internal/landingshed/*.go`, because my context held no list of where the failure record is cleared.

No throwaway repositories created.
