---
round: 1
ledger:
  - key: save-test-pins-os-wording
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised one finding.
The tier0 test of `tmuxrec.Save` compares the whole error string, including the Unix wording of the write cause, so it fails on Windows.
The fix is local: assert the host prefix and match the cause by `errors.Is(err, fs.ErrNotExist)`.
