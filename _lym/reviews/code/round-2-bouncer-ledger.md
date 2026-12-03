---
round: 2
ledger:
  - key: missing-tool-skip-pattern-misses-repo-wordings
    rounds: [1]
    status: resolved
  - key: farm-tool-skip-rerun-overrides-failed-or-timed-out-attempt
    rounds: [1]
    status: resolved
  - key: no-test-tool-skipped-pass-stays-off-green-record
    rounds: [1]
    status: resolved
  - key: tool-skip-detection-reads-any-kept-line
    rounds: [1]
    status: resolved
  - key: tool-skip-line-claims-pass-on-failed-run
    rounds: [1]
    status: resolved
  - key: copies-merge-drops-tool-skips
    rounds: [1]
    status: resolved
---

Round 1 raised its findings against the gate's handling of tests that skip for a missing program, in `internal/gatecli`:
the skip pattern's coverage, the farm rerun on failed or timed-out attempts,
the missing test that a tool-skipped pass is neither recorded green nor carried,
the line read as the skip reason, the tool-skip line on a failed run, and the `--copies` merge.

Round 2 answered each as resolved and raised no finding.
It listed below-BLOCKING notes as rejected, none of them a ledger key:
doc.go's list of matched forms omits `no <program> binary on PATH`;
the pattern misses missing-program wordings without a PATH word, and Windows' `%PATH%` lookup error;
a `--copies` run counts one skipped test once per copy;
and a phrase in the `toolSkipLine` doc comment is garbled.
