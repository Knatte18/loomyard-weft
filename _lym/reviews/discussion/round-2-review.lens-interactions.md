```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked every pair of the record's decisions that act on the same state, and checked each criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 stub × D2 hand-off: held. The stub reads no notes. An old driver's clean reflection archives its notes out of the live directory, so `Land` finds none to copy. The record is non-`.md` and the report name is skipped.
- D1 removal of `LoomFrictionLock` × D2/D4 hub friction lock: held. They are separate locks over separate directories.
- D2 `loom.friction.model` gate × D4 dobby's own model gate: held. The record states the mismatch as an Open risk.
- D2 hand-off lock × D4 non-waiting step lock: held. D4 holds the lock only for file work and the strand stop. D2's wait is bounded and runs outside the land lock.
- D2 temp-file cleanup × D4 removal of empty or temp-only subdirectories: held. Both run under the same lock.
- D2 rename into place × D4 delete-by-path settle and "a later note stays": **broken**, see finding 1.
- D2 mark in `runMarkerSuffixes` × fresh seed of a reused slug: **broken**, same root as finding 1. The fresh seed clears the mark and the new worktree reuses note names.
- D2 mark × goto back to `Run-Shed`: held. `friction.NotePath` picks a free name in the live directory, and copying leaves the old notes there, so the re-run child's notes get new names.
- D3 `runs/&lt;slug&gt;/` × D4 scan, count, record and attempt directory × D5 grouped list: held on paper. All read the one new scan.
- D4 starter-owns settle × D4 24-hour any-dobby clear × retry state: held. The record leaves unstated whether a 24-hour clear counts a failed attempt; this is minor and not reported.
- D4 report path in the attempt directory × D5 tent board-note "clean report": held.
- D6 predicate × D2 pause wait in `Land` (Stuck, then goto to `Land`): held. The current row `Land` is past `Close-Window`, so no window reopens.
- D6 predicate × goto to `Run-Shed` or earlier: held. The predicate reads the current row only.
- D6 `Close-Window` × D7 no run place change: held.
- D1 × D6, and D5 × D6: no shared state.
- Criterion 1 × D1, criterion 2 × D2/D3, criterion 3 × D3/D4, criterion 5 × D6, criterion 6 × D6: held.
- Constraints: run-records against D2/D4, lym-files against D3/D4, cwd-resolution against D2: held.

**Findings**

1. **MEDIUM, design**, `_lym/discussion/decision-record.md#D2` (the rename-into-place sentence, changed this round). With D4 it can lose a note.
   - D2 renames each note into `runs/&lt;slug&gt;/&lt;name&gt;` with no check for an existing file of that name.
   - The note names are not unique across runs of one slug. `friction.NotePath` (`internal/friction/friction.go:124-152`) only looks for a free name in the task worktree's own live directory. A fresh run of a reused slug starts with an empty live directory and reuses names such as `&lt;id&gt;.md`. The fresh seed also clears the D2 mark, since it sits in `runMarkerSuffixes` (`internal/battenshed/rownotice.go:30-35`, cleared by `ClearRunMarkers` from `seedAbsentStatus` at `internal/battencli/arm.go:896`).
   - Notes can wait in the hub directory for a long time: below `reflect_every`, while the dobby's model is empty, or while every dobby is down (Open risks). So the second run's rename can overwrite the first run's note before any reflection covered it. That breaks the rule the Constraints set for `PATTERN-run-records`, that no note is deleted before a reflection covers it.
   - When the overwritten path is in a reflection's covered list, D4's settle deletes the newer note. That breaks D4's claim that a note reaching the hub directory after the record was written stays for the next reflection.
   - Fix: D2 renames with no overwrite and picks a free name in the run subdirectory, as `NotePath` does. Alternatively, the settle records each covered note's identity, such as size and modification time, and deletes only a note that still matches.

Tool calls:
1. Grepped `internal/friction/*.go` for note naming. The manifest did not cover how note file names are chosen, which decides whether the D2 rename can collide.

No throwaway repository was created.
