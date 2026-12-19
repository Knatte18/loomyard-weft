Fixed both `citation-symbol-missing` findings on line 63 of `decision-record.md`:

- `shuttleengine.classifyDeadlineExpiry` is now `shuttleengine.Run.classifyDeadlineExpiry`.
- `shuttleengine.finishedDespiteMechanismFailure` is now `shuttleengine.Run.finishedDespiteMechanismFailure`.

Both are methods on `Run`, so no decision changed.
`lym loom validate-discussion` passes.
Nothing was left unfixed.
