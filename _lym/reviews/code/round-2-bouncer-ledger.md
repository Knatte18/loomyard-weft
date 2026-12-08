---
round: 2
ledger:
    - key: accept-records-any-text-as-path
      rounds:
        - 1
      status: resolved
    - key: accept-writes-snapshot-before-commit
      rounds:
        - 1
      status: resolved
    - key: reconcile-exemption-seams-untested
      rounds:
        - 1
      status: resolved
    - key: time-dropped-change-reported-restored
      rounds:
        - 1
      status: resolved
    - key: goto-mismatched-records-keeps-snapshot-silently
      rounds:
        - 1
      status: resolved
    - key: goto-hook-skips-reopen-on-park-error
      rounds:
        - 1
      status: resolved
    - key: accepted-untracked-keeps-old-copy
      rounds:
        - 1
      status: resolved
    - key: reconcile-exemption-trusts-subject
      rounds:
        - 1
      status: resolved
    - key: drift-verify-seam-checks-miss-new-seams
      rounds:
        - 1
      status: resolved
    - key: goto-hook-reopen-untested
      rounds:
        - 1
      status: resolved
    - key: no-flow-test-idle-ask-span
      rounds:
        - 1
      status: resolved
    - key: amend-subtest-named-three-flags
      rounds:
        - 1
      status: resolved
    - key: records-commit-sha-unused
      rounds:
        - 1
      status: resolved
    - key: verify-go-past-file-length-ratchet
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened thirteen keys around the accept form of `lym drift amend`, the goto hook's reopen of the judge window, and the reconcile exemption.
Round 2's review marks all of them resolved:
the accept form checks each spec against the last guard halt and writes the snapshot only after the records commit;
real-pair tests cover the fabric readings and the subject marking;
the goto hook returns `ErrRecordsDiffer` with a runnable way forward and joins the park error;
the exemption requires every path to sit directly in the config directory.

The round-1 fixes added seam checks and a left-out list to `internal/driftengine/verify.go`, pushing it to 1384 lines, past its 1374 ratchet entry.
That opens `verify-go-past-file-length-ratchet` at BLOCKING; its fix moves code out of the file and lowers the entry to the new count.
