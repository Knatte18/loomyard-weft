```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff. For each changed function and branch, run a concrete case, including boundary and failure inputs.

**Per function or branch: the case run, and whether it is correct**
- `settleLaunchReread` (`internal/orchengine/state.go:553`):
  - `RoleRereadOnLaunch` false: no-op. Correct.
  - On-launch, unlimited, `At` = `LaunchedAt` + 1s: settles. Correct.
  - `At` equal to `LaunchedAt`: kept. Correct.
  - Zero `At`: kept, which is conservative. Correct.
  - Limited turn end: kept. Correct.
- `tick` (`watcher.go:360-369`): a fresh launch whose events file holds the skill-load turn ends (all before `LaunchedAt`, since `Runner.Start` sends the prompt only after they end, `run.go:834-847`) and then the pointer's turn end. `lastTurnEnd` is the pointer's, so the reread settles. The save is gated by `readingChanged`, which is always true when `lastTurnEnd` is set. Correct.
- `tick`, restart branch: `restartOnTurnEnd` returns before the settle, and the restart's own launch writes the fields. Correct.
- `RenderRestartPromptFor` (`prompt.go:277`):
  - Owed set, file current, idle: names the role. Correct.
  - `roleFilesChangedSince` fails: returns `("", false, err)`. Correct.
  - Render fails: returns `reread` true with `err`, and every caller drops `reread` on `err`. Correct.
- `resumeOrch` (`start.go:935`):
  - Held-holder second start: the same `reread` is returned. Correct.
  - `endOwnHolder` fails: returns false with the error, and nothing is saved. Correct.
- `launchOrch` (`start.go:903`):
  - Resume OK: returns `reread`. Correct.
  - `ErrNoTranscript` fallback: fresh launch with `namesRole` true. Correct.
  - `ChooseStartPrompt` fails: false with the error. Correct.
  - Start and handoff stencils both carry `role_path`. Correct.
- `relaunchStrand` (`start.go:881-883`): both fields set to `namesRole`. When `saveFreshLaunch` fails, the old state keeps its owed flag, which costs at worst a spurious reread. Correct.
- `ResetForFreshLaunch` (`state.go:504`): keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch`. In `adoptStrand` it also moves `LaunchedAt` past any role change the adopted session never read; see finding 3.
- `tickClearing` (`watcher.go:1216`):
  - `/clear` typed: owed is set, then saved through `startReload`→`enter`.
  - `removeSatisfiedRequest` fails before the owe: the saved phase is still `clearing`, so `inCycle` covers a restart. Correct.
- `startAutoReload` (`watcher.go:1246-1250`):
  - Hold refused: returns before `oweRoleReread`, and nothing is persisted. Wrong; see finding 1.
  - Render fails: owed is saved through `toIdle`. Correct.
  - `RenderReloadPrompt` fails: returns the error with owed unsaved, but `compactedAt` is kept, so the next tick retries. Correct.
- `reloadAfterCompaction` (`watcher_compact.go:46`): a role render failure and a resume-stencil failure both save owed through `toIdle`. Correct.
- `typeReloadStep`, hook-delivered branch (`watcher.go:1319-1322`): settles when the hook writes the pointer into the context, before the session has run any turn on it. This contradicts the documented contract; see finding 2.
- `tickResuming`:
  - Pointer turn end: settles. Correct.
  - Pointer timeout (`watcher.go:1444-1447`): stays owed. Correct.
  - Withdrawn step (`watcher.go:1407`): stays owed. Correct.
- `oweRoleReread` / `settleRoleReread`: trivial setters. Correct.

**Findings**

1. MEDIUM · design · `internal/orchengine/watcher.go:1246-1250` (`startAutoReload`). An auto-compaction is recorded as owing a reread only after the creel hold is taken.
   - When the hold is refused, the code returns before `oweRoleReread` and nothing is saved. The same happens while `pauseTick` holds the tick (`watcher.go:390-396`) or a usage limit routes the tick to `tickUsageLimit` (`watcher.go:410-411`).
   - During that window the compaction lives only in memory, in `w.compactedAt`.
   - A restart in that window resets `CompactionBaseline` to the launch time (`state.go:505`), so the boundary is never seen again. The restart pointer then names no role, because the flag is unset, the phase is idle and the role files are unchanged.
   - Result: a session that lost its role to the compaction is resumed without a reread, which is the gap the task closes.
   - Fix: persist `oweRoleReread` when the boundary is first detected, before the hold check.
   - Evidence: `watcher.go:325-340`, `watcher.go:944-946`, `watcher.go:1246-1253`, `state.go:505`.

2. LOW · design · `internal/orchengine/watcher.go:1319-1322`. The flag is cleared on hook delivery, which is not a turn end.
   - The session-start hook only adds the pointer to the context; the session has not yet run a turn on it.
   - The `State` doc (`state.go:56-57`) and `doc.go` both say only a turn end showing the session read the pointer clears it.
   - Either the code or the contract is wrong: a restart before the session's next turn resumes with no role named in the restart pointer.

3. LOW · design · `internal/orchcli/start.go:1038-1040` (`adoptStrand`), via `ResetForFreshLaunch`. Adopting a live strand moves `LaunchedAt` to the adopt time without recording a reread.
   - A role file changed after the old `LaunchedAt`, which the adopted session never read, then compares as older than `LaunchedAt`.
   - The next restart pointer omits the role, which is the record's "a later launch moves LaunchedAt past the change" case for the adopt path.
   - Fix: set `RoleRereadOwed` from `roleFilesChangedSince(old LaunchedAt)` before the reset.

Tool calls:
- grep in `internal/shuttleengine` for how `Event.At` is set and its precision (no match): my context lacked the `Event.At` definition.
- grep for `type Event struct`, to read the `At` field's doc: the same gap, needed for the second-boundary cases.

No throwaway repositories created.
