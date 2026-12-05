---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/orchengine/watcher.go:332
    summary: An auto-compaction owes the reread only once startAutoReload takes the creel hold, so a restart while the hold is refused, the hub is paused or a usage limit holds the tick resumes a compacted session with no role named
    fix: "In Watcher.tick, in the `case boundary.TurnEndsAfter == 1 && boundary.ReadTurnEndAfter:` branch (internal/orchengine/watcher.go:330-332), call `oweRoleReread(&st)` beside `compactedAt = boundary.At`. The state is saved at watcher.go:365-369, since readingChanged is true whenever lastTurnEnd is set, and settleLaunchReread at watcher.go:363 then no-ops because oweRoleReread clears RoleRereadOnLaunch. Keep the existing oweRoleReread call in startAutoReload. Add the assertion `st.RoleRereadOwed` after the compaction's turn end to the existing auto-compaction test whose hold is refused, or to TestWatcher_AutoCompactionReloadGoesIdleWhenTheRoleRenderFails; unverified which existing test refuses the hold."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/orchengine/state_test.go:287
    summary: No test pins that ResetForFreshLaunch keeps RoleRereadOwed and clears RoleRereadOnLaunch, the adopt and other-strand reset path where dropping the flag loses the reread this task keeps
    fix: "In TestResetForFreshLaunch (internal/orchengine/state_test.go:287), in its idle subtest, seed `RoleRereadOwed: true, RoleRereadOnLaunch: true` and assert the reset state has RoleRereadOwed true and RoleRereadOnLaunch false, with literal expected values."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/start.go:1038
    summary: adoptStrand binds a live strand whose launch and reads are unknown, moves LaunchedAt to the adopt time and records no reread, so a role change the adopted session never read is never named by a later restart pointer
    fix: "In adoptStrand (internal/orchcli/start.go:1038-1039), after `next := orchengine.ResetForFreshLaunch(st, guid, time.Now())`, set `next.RoleRereadOwed = true`, since no pointer this start typed is known to have reached the adopted session; RoleRereadOnLaunch stays false, so only a reload pointer or a later launch settles it. Update the adoptStrand doc comment to say the adopt owes a role reread."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchengine/state.go:171
    summary: The State.RoleRereadOwed comment and the orchengine package doc say only a turn end clears the owed reread, but typeReloadStep also clears it when the session-start hook delivered the reload pointer
    fix: "In internal/orchengine/state.go:171-172 replace `Only a turn end showing that the session read a pointer naming the role clears it,` with `Only a turn end showing that the session read a pointer naming the role, or the session-start hook delivering that pointer, clears it,`. In internal/orchengine/doc.go:38 make the same change to `only a turn end showing that the session read such a pointer clears it`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/orch/orch-template-restart.md:5
    summary: The restart stencil's header and the RenderRestartPrompt doc still name only a role changed after the launch or one lost from the context as the reread's cause, not a reread an earlier unread pointer still owes
    fix: "In contracts/stencils/orch/orch-template-restart.md:5, after `or the session may have lost the role from its context` add `, or a reread an earlier pointer asked for is still owed`. In internal/orchengine/prompt.go:258 change `Reread is for a role changed after the session's launch, or one the session may no longer hold.` to `Reread is for a role changed after the session's launch, one the session may no longer hold, or a reread an earlier pointer asked for that the session has not yet read.` Unverified whether the stencil's lym-stencil build header needs regenerating after the edit."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/orchengine/watcher_compact_test.go:512
    summary: No test asserts that a completed /compact cycle owes the role reread, so removing oweRoleReread from reloadAfterCompaction fails no test
    fix: "In TestCompact_CycleReloadsPluginsThenPointerNamingTheNote (internal/orchengine/watcher_compact_test.go:512), at the point the state reads PhaseResuming after the compaction boundary, assert `st.RoleRereadOwed` is true, and after the pointer's turn end assert it is false. Unverified that the test still fails once the oweRoleReread call is removed, since the existing assertions there were not read."
---

The diff does what the board entry asks.
`State.RoleRereadOwed` survives every launch that moves `State.LaunchedAt`, and the restart pointer names the role while the flag is set.
The phase list is checked and kept as a backstop, and the flag covers its edges: a pointer timeout, a withdrawn reload step and a failed role render.
The launch-side flag is set from what each pointer said.
That holds for the resume, the held-holder second start, the fallback to a fresh launch after a missing transcript, and the handoff and start stencils.
`settleLaunchReread`'s `After(LaunchedAt)` test separates the skill-load turn from the pointer's turn.
`Runner.Start` returns only after the skill-load turns end and the pointer is sent (`internal/shuttleengine/run.go:834-847`), and `LaunchedAt` is taken after that return.
A turn end read before the launch is never counted again, since it falls at or before `LaunchedAt`.
A config-driven role change reaches the session through the file times, because `RenderRoleFile` runs before every launch and rewrites a file only when its text changes.
An old state file decodes both fields as false and keeps the file-time and phase checks the old code made, so it loses no reread the old logic asked for.
The commit's `Root-Cause:` trailer names the defect the diff removes, and the file-length entries match the new line counts.

### [MEDIUM] An auto-compaction waiting on its hold owes no reread

**Location:** `internal/orchengine/watcher.go:332`

**Issue:** `tick` holds a detected auto-compaction only in `w.compactedAt`, which is memory.
`startAutoReload` calls `oweRoleReread` only after `renewHold` succeeds (`watcher.go:1246-1250`).
The tick also never reaches it while `pauseTick` holds the tick or a usage limit routes it to `tickUsageLimit`.
A restart in that window runs `ResetForFreshLaunch`, which moves `CompactionBaseline` to the launch time (`state.go:505`), so the boundary is never found again.
The restart pointer names no role either: the flag is unset, the phase is idle and the role files are unchanged.
The resumed session lost the role to the compaction and is never asked to reread it.

### [MEDIUM] The reset's keep-and-clear of the reread fields is untested

**Location:** `internal/orchengine/state_test.go:287`

**Issue:** `ResetForFreshLaunch` keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch` (`state.go:500-507`), and `adoptStrand` and the watcher's `resetForOtherStrand` depend on it.
`TestStart_ResumesTheRecordedSession` cannot catch a break, because `relaunchStrand` overwrites both fields after the reset (`start.go:883`).
A reset that dropped the owed flag would bring back the lost reread this task fixes, and no test would fail.

### [LOW] An adopt moves LaunchedAt without owing a reread

**Location:** `internal/orchcli/start.go:1038`

**Issue:** `adoptStrand` binds a live strand this start did not launch and sets `LaunchedAt` to the adopt time.
A role file rendered before the adopt then compares as older than `LaunchedAt`, whether or not the adopted session read it.
A later restart pointer omits the role unless the flag happened to be owed already.
That is the board entry's "a later launch moves `State.LaunchedAt` past the change" case, on the adopt path.

### [LOW] The flag's doc omits the hook-delivery settle

**Location:** `internal/orchengine/state.go:171`

**Issue:** `typeReloadStep` settles the reread when the session-start hook delivered the reload pointer (`watcher.go:1319-1322`).
The `State` field comment and `doc.go:38` say only a turn end clears it.
The code is sound, since the delivered pointer stays in the session's transcript through a resume, but the two comments contradict it and the change description.

### [LOW] The restart stencil header names the reread's old causes only

**Location:** `contracts/stencils/orch/orch-template-restart.md:5`

**Issue:** The header says the reread marker is set only for a role changed after the launch or lost from the context.
The `RenderRestartPrompt` doc at `prompt.go:258` says the same.
The diff also sets the marker for a reread an earlier pointer still owes.
The rendered pointer text itself stays accurate.

### [LOW] The compact cycle's owe has no test

**Location:** `internal/orchengine/watcher_compact_test.go:512`

**Issue:** A grep of the tests finds `RoleRereadOwed` asserted on the clear cycle, the pointer timeout and the auto-compaction render failure, but never on the `/compact` cycle.
Removing `oweRoleReread` from `reloadAfterCompaction` (`watcher_compact.go:46`) would fail no test.
A compact-cycle reload that then timed out would return to idle owing nothing.

## Rejected

- The correctness lens's claim that clearing the flag on hook delivery is a code defect: the hook writes the pointer into the session's context, which a resume keeps, so the session still acts on it. Only the doc mismatch stands, as the LOW consistency finding above.
- The correctness lens's proposed fix for the adopt gap, `roleFilesChangedSince` against the old `LaunchedAt`, is replaced in the kept finding: that time belongs to the session the state recorded, not the adopted one.
