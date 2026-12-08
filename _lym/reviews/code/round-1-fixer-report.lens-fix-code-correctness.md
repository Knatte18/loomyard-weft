```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I checked each branch the fix added or changed on concrete inputs, and every test it added fails with its defect in place.

- **`acceptedJudgeSnapshot` and `haltedPaths` (F1):**
  - Halt text "code: a.go was changed" gives the key `code:a.go`, so the spec "code: a.go" is accepted.
  - A pasted whole halt line gives `rel` "a.go was changed", which is not a key, so it is refused.
  - "code:HEAD" is refused, since a HEAD-moved text matches no verb suffix.
  - A scratch spec with no scratch directory fails `fileOf` first and gets the form refusal.
  - A nil `GuardHalt` gives an empty map, so every spec is refused.
- **`Amend` (F2):**
  - Mismatched records are refused before the snapshot is read, and `err` from `acceptedJudgeSnapshot` is returned with nothing written.
  - A `WriteRecords` failure returns before the snapshot write.
  - The entries, restore and discard forms return straight after `WriteRecords`, as before.
- **`writeAcceptedJudgeSnapshot` (F7):**
  - An accepted untracked deletion keeps an absent hash in `Untracked` and removes the copy; a later check finds absent against absent and names no change.
  - A missing copy (`ErrNotExist`) is tolerated.
  - Scratch specs are skipped because `checkoutOf` returns nil.
- **`changedSince` (F4):** with a.go restored, b.go still named and d.go left out by time, the lead reads "restored …: a.go; left out …: d.go".
- **`ReopenJudgeWindow` (F5):** the mismatch case is reached only for an open session whose snapshot was not already set aside. Its one caller (`gotoresume.go:50`) wraps the error.
- **`gotoAdmitted` (F6):** `errors.Join(nil, nil)` is nil. A park-mark error together with a successful reopen returns the park error with the snapshot set aside.
- **`recordsCommitsSince` (F8):** with anchor "." the config directory is `_lym/config`, so `_lym/config/beam.yaml` counts as a config file and `_lym/decision-record.md` does not. The reconcile commits only module files directly in that directory, so the `path.Dir` check holds.
- **F9:** `driftDepsFrom` copies all of `env.Drift`, so the new up-front seam checks in `Call` cannot newly fail any recipe-built row. envkit and the shedrecipe test deps fill both seams.
- **F13:** no remaining reader of `RecordsCommit.SHA`.
- **Added tests:** the fixer's red-checks show each one failing with its code broken — the accept rows, the snapshot copy, F4, F11, the shedrecipe seam rows, F5, F6, F10, F3 and F8.

No throwaway repositories created.

Tool calls:
1. grep of `driftDepsFrom` and of the callers of the changed functions — I had not seen whether the recipe's deps copy carries the new seams, or who calls `ReopenJudgeWindow` and the accept helpers.
2. sed of the `driftDepsFrom` body — the grep output cut it short.
