---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: docs/research/farm-build-store-timing.md:65
    summary: The sentence saying the other rows move between repeats of one commit by as much as between the commits is false for two rows of the report's own table, TestFarmListenerLifeCycle and TestFarmRunSurvivesAStalledClientACutServerAndALostListener.
    fix: "In docs/research/farm-build-store-timing.md, replace line 65 with a sentence that names the two rows that moved past their own repeats' spread and keeps the bound the section already gives, for example: \"`TestFarmListenerLifeCycle` ran faster in both after runs (8.60 s and 8.18 s) than in either before run (18.14 s and 25.81 s), and `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` slower (12.07 s and 11.94 s against 4.48 s and 7.66 s); the other rows move in both directions between repeats of one commit by as much as between the commits.\" Then state, in the paragraph after it, that two repeats under uncontrolled load cannot tell whether those two moves come from the change. The figures are those of the table at lines 52-60 and match the runs' logs."
  - id: F2
    severity: MEDIUM
    class: design
    location: docs/research/farm-build-store-timing.md:38
    summary: "The second 85bfd4c7d run's record shows Septim's farm queue on a trim hold at placement (\"trim: the caches hold 8327 MB, over their bound of 8192 MB\"), but the table and the spread paragraph name only the other runs, so the set-up difference behind the 128.2 s outlier that makes up most of the spread goes unstated."
    fix: "In docs/research/farm-build-store-timing.md, extend the last cell of line 38 to read \"one tier2, and a cache trim pending on the farm\", and add one sentence after line 45 saying that this run was placed while Septim's farm held new runs for a trim of its caches over their bound, so it may have started on caches the trim had just emptied, and that this is one more load the study did not control. The hold text is in the `placement.choice.farm_queue.hold` field of `_bolt/.lym/gate/runs/20261205T145603Z-tier2-200625.json`; whether the trim removed caches that run then read is unverified, since no record or log of the run says what the trim removed, so the sentence says \"may\"."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/farm-build-store-timing.md:21
    summary: The Method states each commit's runs came from a worktree reset to it, but names no sign in the records that ties each run to its commit; the records' `worktree` field is that sign and the report does not cite it.
    fix: "In docs/research/farm-build-store-timing.md, after line 22, add one sentence: \"Each run's record names the worktree it ran in, `fbst-before` for the two runs of `85bfd4c7d` and `fbst-after` for the two of `3bef79e21`, and each worktree's head was that commit with no local change.\" Both facts were read: the `worktree` field of the four records, and the two worktrees' `git log -1` and `git status --short` after the runs."
  - id: F4
    severity: NIT
    class: consistency
    location: docs/research/farm-build-store-timing.md:43
    summary: The gap between the means is 11.26 s from the records' unrounded walls (95.83 s and 84.57 s), so it rounds to 11.3 s, not the 11.2 s the line quotes from the rounded means.
    fix: In docs/research/farm-build-store-timing.md line 43, change "11.2 s" to "11.3 s".
---

The review range is `e9aa47b9b..HEAD`: `a52f476b0` adds the tier0 trim test and `be4356cde` adds the study and its index entry.
I checked every figure in the study against the four run records under `_bolt/.lym/gate/runs` and their logs.
Host, wall, package elapsed and slot wait match, and so do the 1197/1189/7/1 counts, the failing test and every per-test second in the second table.
The means are right as well.
The code reading holds.
`filepath.WalkDir` starts with `os.Lstat`, so a cache directory that is a symlink reaches each walk callback as a non-directory, non-regular entry.
The Go build cache's `fileItems`, the module cache's `moduleCacheItems` and the NuGet listing therefore each return no item for it.
`linkSharedCaches` removes only the root's own entry at the cache's name and never touches the target.
The new test would fail if the trim followed a link.
The shared files total 300 KB and are older than the 800 KB log, and the target is 768 KB, so a trim that listed them would remove all three before truncating the log.
The test does not duplicate `TestTrimRemovesEveryKindOfItem`, which covers no links.
The record asked for this test in this form.
The test passed in the task worktree's runs `20261205T150057Z-tier1-298489` and `20261205T150257Z-tier1-338387`.
The `by:` line and "darn writer" follow the index's own preamble example, and the index entry's format and `open` outcome match its neighbours and the report's status.

### [MEDIUM] A claim about the per-test table that two of its rows contradict

**Location:** docs/research/farm-build-store-timing.md:65

**Issue:** `TestFarmListenerLifeCycle` is 18.14 s and 25.81 s before but 8.60 s and 8.18 s after, so both after runs sit below both before runs.
`TestFarmRunSurvivesAStalledClientACutServerAndALostListener` is 4.48 s and 7.66 s before but 12.07 s and 11.94 s after, so both after runs sit above both before runs.
For each of these rows, the gap between the commits exceeds the spread within either commit, so the sentence's "by as much as between the commits" is false for them.

### [MEDIUM] The outlier run's trim hold goes unstated

**Location:** docs/research/farm-build-store-timing.md:38

**Issue:** The record of `20261205T145603Z-tier2-200625` carries `"hold": "trim: the caches hold 8327 MB, over their bound of 8192 MB; new runs wait for the active runs to end"` in its placement queue, beside the one tier2 holder the table names.
That run is the 128.2 s outlier, and the conclusion rests on the spread it creates.
A pending cache trim on the host farm is a set-up difference that the report neither names nor bounds.

### [LOW] The Method does not cite the records' sign that each run ran its commit

**Location:** docs/research/farm-build-store-timing.md:21

**Issue:** The logs carry nothing that tells the commits apart: both commits ran the same 1197 tests, and no log line names the shared-cache path.
The only sign is the record's `worktree` field, `fbst-before` or `fbst-after`, together with those worktrees' heads at `85bfd4c7d` and `3bef79e21`, both clean.
The report claims the reset but cites neither.

### [NIT] A rounding from rounded means

**Location:** docs/research/farm-build-store-timing.md:43

**Issue:** 95.826 s minus 84.567 s is 11.259 s.
