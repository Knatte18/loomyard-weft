```yaml
lens: fix-proposal
outcome: reported
```

**Findings**

1. **LOW**, `pattern/PATTERN-config-layers.md`, the new `beam.account` bullet.
   - The sentence "so `dobbyengine.LookupAccount` skips the task's anchors and the beams above it and the prime decide" is ambiguous. It can be read as "skips the task's anchors and the beams above it", when the code skips only the task's own anchors.
   - The preceding bullets say a worktree that does not set a key "takes its parent worktree's value, up through the beams to the prime". A reader of the new bullet could conclude the beams are skipped.
   - Evidence: the finding's own premise, "`LookupAccount` takes the task's own name and skips the chain anchors of that name", and `summary.md` ("a task takes the value of the beams above it and the prime's").
   - The proposal's wording came from the review, but it is misleading as written.

2. **LOW**, `launchConfigDir` in `accountenv.go` (F1's fix).
   - The proposal's own "unverified" note still stands for a task worktree with no row and `beam.account: auto`.
   - `decideRow` calls `pickRow` on usage records read at carry time. The launch then picks from records that may have changed in between, for example from a sibling's status-line write or a block recorded in the gap.
   - The carry copies into pick A and the launch exports pick B, so the original defect remains for that case.
   - Rows normally exist from the creation pick, so this is rare. The fixer's tests do not cover it, and no comment names it.
   - Evidence: `launchConfigDir` runs `decideRow(file, ..., rowAtLaunch, c.accountSetting)` with no row, so `resolveSetting` takes the `pickRow` branch.

3. **LOW**, `launchConfigDir` (F1's fix).
   - A `LoadConfig(c.dirs)` or `homeDir` error returns an error. The resume path therefore refuses where the old `rowConfigDir` did not load `claude.yaml` at all.
   - The launch would refuse on the same error, so behaviour matches. But `CheckResume` and `CarryTranscript` can now fail on a config error before `knownConfigDirs`, which only logs a warning for the same error, ever runs.
   - This is an inconsistency, not wrong output.

I found no case where the other proposals are wrong.
- F3: `validate-description` accepted `one-way` and `hub`.
- F4: the new hold.go text agrees with `ARecordedAccountOfNoKnownForm…`.
- F5, F6, F7 and F8: the added rows failed under temporary breaks, per the gate output in my context.
- F9: sibling template lines use two spaces.
- F10: the doc now matches `PickAccount`'s write at worktree creation.

**Tool calls:** none. My context already held every file and the gate output.
