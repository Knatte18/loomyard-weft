```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. For each state the record adds or changes, I traced the existing code that writes, resets or reads it.

**Paths traced, per decision**
- D1, `reportengine/stops.go:109` reads halt notes from the live friction dir and its archive siblings. **Survives**: with no archiving the notes stay live and are still read.
- D1, `preflight/preflight.go:36` lists `LoomFrictionArchivesRelPattern`. **Survives**: it matches older archives and nothing new.
- D1, the friction-dir commit probe at `loomcli/sharedbootstrap.go:199-207`. **Survives**.
- D1, `sheddriver/driverules.go:98` reads the envelope's `friction` field. **Survives**: it reads `skipped`.
- D2, `ClearRunMarkers` (`battenshed/rownotice.go:39`) clears the mark only at a fresh seed. **Survives** a crash resume and a goto.
- D2, a `Land` resume after a Stuck re-runs `Call` from the top. **Survives**: the mark stops repeat copies.
- D2, the first-seed clear `ensureFrictionDirAfterSeed` (`loomcli/sharedbootstrap.go:382-387`) together with note naming `friction.NotePath` (`friction/friction.go:138-157`). **Breaks** if the re-run child is re-seeded (finding 1).
- D2, no batten or `battenshed` code writes friction notes, so nothing writes a note after `Land` that the hand-off misses. **Survives**.
- D4, `exitWorktreeGone` (`dobbyengine/loop.go:725`) stops the agents it remembered from the dobby's own state record. **Survives**: the reflection record sits in the hub directory and can still be read once the worktree is gone. Whether the stop reaches the strand is already stated as unverified.
- D4, attempt directories under the dobby's `.lym/beam/`, beside `TidyDir` (`hubgeom/dobbygeom.go:69`). **Survives**: the only `RemoveAll` calls in dobbyengine are the piecer's and the triage agent's on their own directories (`piecer.go:330`, `triageagent.go:242`).
- D6, `reopenWindow` and `pastOpenWindow` (`battencli/arm.go:939-989`) are the only readers of `clientAttached` and the only re-runner of `open_window_command`. **Survives**: once the predicate is added, nothing else opens a task window.
- D6, `shedengine.Goto` (`goto.go:85`) only appends to history. **Survives**: the predicate reads only the current row.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md#D2`
   - Summary: D2's mark records handed-on notes by file name. If the re-run after `lym batten goto` back to `Run-Shed` re-seeds the child loom run, the new notes get names already in the mark, and none of them is handed on.
   - Evidence: a first seed deletes the whole friction directory (`internal/loomcli/sharedbootstrap.go:382-387`). Note names come from an id stem plus the first free number (`internal/friction/friction.go:126-157`). In an emptied directory the re-run's notes therefore take back `id.md`, `id-2.md` and so on, the names the mark already lists.
   - This breaks D2's sentence "after a `lym batten goto` back to `Run-Shed` the re-run child's new notes are handed on".
   - Unverified: whether batten's `Run-Shed` re-seeds the child after a goto or resumes its status. My tool budget ran out before I could read it.
   - Fix: state which one happens. If it re-seeds, key the mark on more than the name (for example name plus size and modification time, or a content hash), or clear it when `Run-Shed` re-seeds.

I created no throwaway repository.

Tool calls:
- Grep for every `open_window_command` use and friction-writer importer: needed to know whether any other path opens a task window or writes notes.
- Grep for the `TidyDir` geometry and `RemoveAll` in dobbyengine and beamcli: needed to know whether anything else deletes the attempt directories.
- Grep for the friction package's exported functions and its importers: needed to know whether batten writes notes after `Land`.
- Grep for readers of the friction status and the archive pattern: needed to cover D1's readers outside the manifest.
- Read of `loomcli/sharedbootstrap.go` at the friction commit probe: needed to see how the live friction dir is read at seed.
- Read of `loomengine` `LoomDurableDir`, `friction.NotePath` and `ensureFrictionDirAfterSeed`: needed to check how note names are chosen and when the directory is cleared, for D2's mark.
