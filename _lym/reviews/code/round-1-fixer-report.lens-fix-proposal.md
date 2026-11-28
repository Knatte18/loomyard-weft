```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were carried out (F1–F5).

One finding.

- **LOW**, `tools/sandbox/SANDBOX-FABRIC-SUITE.md` around line 438, a sibling of the F3 change: the sandbox criterion was left unqualified and is now too broad for the code store.
  - **Text:** it describes a hub with "no unpushed commit and no ignored file but links, the files and directories lym writes itself, and the lock files earlier layouts left" across the code store, records store and `_bolt`, and expects `--reset` to proceed.
  - **Case:** a hub with an ignored `board.lock` in the prime code store fits that description. After F3 it is refused, because the prime entry in `hubWorkOriginLacks` leaves `mayHoldEarlierLocks` false. The new row `EarlierLockFileNameInTheCodeStore` asserts that refusal.
  - **Fix:** limit the lock-file exception there to the records store and the `_bolt` checkout.

I built no failing case against the proposals for F1, F2, F4 or F5, or against the code half of F3. I checked these by reading the code and ran no mutations.

Tool calls:
1. `git grep` for other descriptions of the skip: my context held only `clone.go`, `doc.go` and the tests.
2. Read `SANDBOX-FABRIC-SUITE.md`, `fabriccli/doc.go` and `fabriccli/fabric.go` excerpts: the grep showed only single lines.
