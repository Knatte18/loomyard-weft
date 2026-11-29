```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the set searches behind the review's findings.

Findings left unchecked: none.

- **F1 (the table's rows):** both rows carry `wantResumeMessage`, and each value matches its branch in `resume.go`.
- **F2 (the moved helpers):** `seedGoRun`, `plantStuckAtRecordSeed` and `runLymVerb` (with `lymVerbTimeout`) all have callers in the tier-2 file. `readRunStatus` was the only one without, and it is back beside its only caller. The summary's list of moved helpers now agrees.
- **F3 (the helper header's tag claim):** the claim is gone from `smoke_helpers_test.go`.
- **F4 (the wait's callers):** the trimmed message and the qualified doc comment hold for both the call in `smoke_test.go` and the calls in the new test.

no findings

Outside the change set, so not a finding: `smoke_gate_test.go:17-18` and `integration_driverbootstrap_test.go:13` still speak of build tags.

Tool calls:
1. `git grep` for the moved helpers' callers: my context held no package-wide search for all of them.
2. `git grep` for tag and tier wording in the package's test files: other file headers were not in my context.
3. `git grep` for `waitForCurrentProducer` and startup-window claims: I needed to confirm the caller set after the edits.
