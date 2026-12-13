```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed.

1. **MEDIUM**, `internal/dobbyengine/reinterpret.go`, `FlagTriageBatchCap` (both `raise` messages): the advice always says `--set triage_batch_min=240` "to let them wait longer", even when the set value is already 240 or more.
   - With `triage_batch_min: 600` in the hub or a worktree file, the line reads "to let them wait longer, run `lym config beam --set triage_batch_min=240`". Following it shortens the wait from 600 to 240.
   - Nothing compares `value` with 240, and no `TestFlagTriageBatchCap` row covers a value at or above it.

2. **MEDIUM**, `internal/boardcli/cli.go:190` and `internal/retrocli/cli.go:259`, the new `cfg.HubShortname` wiring: no test fails if either line is removed.
   - `stampFiledBy` now stamps nothing while `HubShortname` is empty, so dropping the `boardcli` line stops every `filed_by` stamp from `lym board upsert`. Run notes then silently stop waiting for their run.
   - `TestTaskCreationGuard` and `TestHubIntakeDeps_ReadsTheBoard` both set `HubShortname` by hand, and a grep of `internal/boardcli` and `internal/retrocli` finds no test naming `HubShortname` or `filed_by`.
   - Before this fix the stamp needed only `StrandName`, so this way of breaking it is new.

The other changed code held on the inputs I traced: `RunStatusState`, `filingRunInFlight`, the `sweepCandidates` skip, the `stampFiledBy` shortname check and the reinterpretation's registration. The shortname the two CLIs read comes from the same `ReadShortname(BoltDir)` call that `hubgeom` uses.

Tool calls (1 of 6):
- One grep for where `hubgeom` gets the shortname and for tests of the new wiring in `boardcli` and `retrocli`; my context showed neither.
