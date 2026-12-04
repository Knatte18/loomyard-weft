```yaml
lens: fix-code-correctness
outcome: reported
```

Task: code-correctness check of the F1/F2 fix to the restore-failure label.

no findings

What I traced:
- `failedRunLabel` with `{code: 1, restoreError: "NU1301", restoreOnFarm: true}`: the four verbs match the four arguments, and the output equals the changed `want`. With `restoreOnFarm` false, the label ends after "re-run the same command)".
- `report`: `record` is a copy of `result.record`, and the only writer of `Host` seen in the `gatecli`/`gateslot` grep is `farmattempt.go:477`. A farm attempt with a verdict therefore gets `restoreOnFarm` true. A local run, or the local rerun in `rerunAfterFarm`, gets false. Carried runs have a nil log, so `restoreError` is "".
- Test: the changed `NuGetRestoreError` row fails if the old "so it was not rerun" clause returns, and the parent's red-check showed it failing with the `restoreOnFarm` condition inverted. No row pins the local wording or the `record.Host != ""` wiring; under the rubric that is not a finding.
- `restoreOnFarm` is a new `runEnd` field, and its zero value is right for the other `runEnd` literals.

Tool calls: none. No throwaway repositories created.
