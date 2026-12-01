```yaml
lens: code-correctness
outcome: reported
```

The code-correctness fork reviewed the diff and found 3 MEDIUM and 3 LOW defects, all class `design`.

**Functions and branches traced:**
- `TaskSettingChainFromBoard`:
  - empty slug: correct.
  - slug the board lacks, falling to `parentOfChain`: correct.
  - task under plain project under beam: correct.
  - done beam absent: correct.
  - project loop: correct.
  - dangling project link: correct.
  - present worktree whose anchor fails: error, correct.
- `parentOfChain` with the head absent: head kept with an empty anchor, `Entry` true. Correct.
- `lookupWithPlace`:
  - absent beam with `beam.autonomy`: passed over, correct.
  - absent beam with `beam.account`: stops, but the error's first way forward is wrong when the chain's head is a beam (F5).
  - task with a worktree and `beam.account`: skips the files and reads the entry, correct.
  - entry `run_settings` with the key unset: continues, correct.
  - file read error: returned, correct.
- `fileTaskSetting` and `entryTaskSetting`, with the key unset, set, and the account empty: correct.
- `LookupPlanAhead` on an entry with no worktree: correct.
- `worktreeAccount`:
  - beam kind with the slug off the board: `Entry` cleared, so the beam's files are read. Correct.
  - prime: correct.
- `readBeamSetting` with the account reaching an absent beam: unread with an info line, correct.
- `readTaskSettings` when the chain fails to build: `Account` is left at its zero value instead of unread (F4).
- `ResolveWorktreeAccount`:
  - `keepRow` false, then the pick refused: the row was already dropped, and the resume resolves afresh. Correct.
  - `NamedWorktree` fails: error returned, correct.
- `CreateWorktree`, refusal after `Add` but before the fresh resolution: the resume keeps a stale row (F1).
- `runForeground`'s pair loop, `ResolveAccount` refused: the stop names the wrong way forward (F2).
- `takeOverRuns`:
  - `ResolveAccount` refused: re-run is named, correct.
  - pair already local: no resolution afresh (F6).
- `dropAccountRow`:
  - successful removal: row dropped, correct.
  - failed drop: Warn only, correct.
- `HeldAccount`: missing row, unusable row and unreadable file all correct.
- `listedAccountCells` and `resolveListedAccount`:
  - root: prime-only chain, correct.
  - absent beam: unresolved cell, correct.
  - `auto` row: "runs on" shown, correct.
  - fixed entry changed after its row was written: "runs on" shown, correct.
  - failure: unread cell plus one warning, correct.
- `RenderCompact` with nil accounts: column left out, correct.
- `checkProjectRunSettings`:
  - nil settings: passes, correct.
  - another module: refused, correct.
  - `beam.max_runs`: refused, correct.
  - `beam.account`: refused, correct.
  - empty `beam` map: passes, correct.
- `checkProjectFields` on a beam with `run_settings`: refused, correct.
- Ownership write's beam flip of a plain project that carries `run_settings`: unchecked (F3).
- `planAheadReader.judge`: builds from the full board reading, correct.

**Findings:**

- **F1, MEDIUM, design, `internal/battencli/wire.go:1221-1236`.** A new worktree can keep a stale account row from its slug.
  - The old row is dropped only inside `resolveAccount(..., false)`, which runs after `top.Add`, `refuseHeldMember` and `reconcileTaskPair`.
  - If either of those two refuses or fails, or the process crashes before the resolution, the resume finds a complete pair.
  - The resume then takes the `keepRow` true branch (`wire.go:1164-1174`), and `PickAccount` uses `rowKeep`, which keeps any usable row unchecked (`accountrow.go:98-99`).
  - So a surviving row from an earlier pair of the same slug is kept, not resolved from the entry's current value.
  - The summary claims "a resolution refused after the add then leaves no stale row". That holds only for a refusal of the resolution itself.

- **F2, MEDIUM, design, `internal/adoptcli/foreground.go:128-129`.** A refused account resolution in the adopt's pair loop names the wrong way forward.
  - It stops the adopt with "fix what the refusal names, then start the worktree's run".
  - At that point the hold stands, and the takeover, catch-up, check and dobby start never ran.
  - Re-running `lym adopt`, which skips resolution for the now-local pair, is what finishes the adopt. The `takeOverRuns` branch (`foreground.go:333-334`) names that re-run, but this branch omits it.

- **F3, MEDIUM, design, `internal/boardengine/ownerset.go:283-285`.** Making a plain project a beam does not check or clear its `run_settings`.
  - The write sets `entry.Beam = true` without running `normalizeTask` or `checkProjectFields`, and `boardCriticalSectionRollingBack` (`board.go:95-175`) does not re-check entries.
  - Now that a plain project may carry `run_settings` (`task.go:389-393`), such a project becomes a beam that still stores them.
  - `TaskSettingChainFromBoard` never reads a beam's entry values (`tasksetting.go` diff, the `Beam` branch), so the settings are silently dropped.
  - Every later upsert of that beam is refused by `checkProjectFields` until the field is removed.

- **F4, LOW, design, `internal/hubgeom/beammodes.go:126-127`.** When `TaskSettingChain` fails, `readTaskSettings` marks only autonomy, pull request and window placement unread.
  - The new `Account` field stays as a zero `SettingValue`, so the README shows an empty account instead of "not read".
  - This path is more reachable now that the chain reads the board.

- **F5, LOW, design, `internal/dobbyengine/tasksetting.go:107-109` and `244`.** The absent-beam error can offer a way forward the board refuses.
  - The error takes `Task` from `chain.Places[0].Name` and always offers "set account on the board entry of &lt;Task&gt; with `lym board upsert`".
  - When the head is a beam, as in adopting or creating a nested beam whose parent beam is on another machine, that way forward is refused by `checkProjectFields` (`task.go:386-387`).
  - The error now stops the adopt or create where the old code only logged.

- **F6, LOW, design, `internal/adoptcli/foreground.go:121-123` and `328-336`.** A takeover whose pair is already on this machine skips `ResolveAccount`.
  - Its row from an earlier stint on this machine is kept as it is, not resolved afresh from the entry's current value as the added entry "A worktree's account is machine-local and resolved anew on takeover" asks.
  - This requires a pair that survived an earlier handover removal, so it is narrow.

**Tool calls:**
1. `internal/battencli/dobbyreads.go:600-640`, `boardengine.ReadTasks` and `hubgeom.pairIsBeam`: to confirm which board reading `planAheadReader` builds its chains from, and how a new beam pair's kind is read. Neither was in the manifest.

No throwaway repositories were created.
