```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (the F1 and F2 test edits and the change-description edit).

no findings

Traced:
- **Capture, verb refuses** (`!env.OK`): `FailedCaptureError(rec)` opens with `wantError`, so the assertion holds.
- **Capture, verb succeeds with the child recorded** (`env.OK`): the state can read `failed` only if the refusal at `cli.go:240-241` did not fire. `awaitStart` returns `startRecorded` only for a record with the child's pid, so correct code cannot trip the new check.
- **Queued start:** the state is `queued`, so neither new check fires.
- **Moved `wantError`:** it is declared before both uses.
- **Findings check:** the three fragments match `describeCell`'s `%q` wording, and a dropped `findings` key yields `""`, which fails all three.

Note for the fixer-report, not a finding: in an unmodified run, the F1 checks catch a broken or removed refusal only when the verb reads the record already failed. The red checks forced that branch with a temporary 5 s sleep, so the report should say so.

Tool calls:
1. Read `awaitStart` and `startFailure` in `internal/driftengine/spawn.go`: my context held only the start of `StartCapture`, not how it decides that the child recorded its start.
