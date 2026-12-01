```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering everything outside the diff's lines that its changes force.

**Per change, the set found:**

1. **Config writes in `configengine` go through `fsx.AtomicWriteBytes` (`Set`, `Unset`, `setEntries`, `setSparse`, `scaffoldIfMissing`, the `Edit`/`EditPath` restores).**
   - Callers: `configcli` and `hubreconcile` reach these functions unchanged, since the signatures did not change. Covered.
   - Package docs: `internal/configengine/doc.go` and the `set.go` header both say writes now replace the file through a rename. Covered.
   - Other `configengine` writers: a grep of non-test files finds no `os.WriteFile`, `os.Create` or `OpenFile` left. Covered.
   - Listener file watch: `farmlisten.watchDrainFiles` watches the parent directory for the base names (`internal/farmlisten/drain.go:81-91`). It signals on "written, replaced or removed", so a rename still wakes the drain check. Covered.
   - File mode changes from 0644 to 0600 (the temp file's mode):
     - No test in `configengine` or `configcli` asserts a config file's mode.
     - No pattern file names a config file mode.
     - Other config writers already use `AtomicWriteBytes`.
     - The summary's "Design decisions" section states the mode change. Covered.
   - Symlinked layer files: neither `configengine` nor `configcli` creates or follows a symlink. Nothing found that a rename-over-symlink would break.
   - PATTERN-config-layers: writes still go only through `configengine`, and the background says nothing about how the write is done. Nothing left wrong.

2. **`rereadListenerConfig` in `gatecli/farm.go` treats empty or whitespace-only files as unreadable and keeps the last config.**
   - Callers: only the `draining` closure in `runFarmListen` (`farm.go:136`). The first read at `farm.go:99` still uses `gateslot.LoadConfig` directly.
   - `gatecli/doc.go:407` carries the new sentence. Covered.
   - The comment at `farm.go:133` ("A config or token that cannot be read, such as one being written, keeps what was last read") still holds. Covered.
   - `listenerDrainCause` is unchanged, and its test `TestListenerDrainCause` still applies. Covered.

3. **Test changes.** The `TestSet` runner assertion and `TestRereadListenerConfig` read only what is in context. They force nothing outside the diff.

4. **Commit messages and trailers.**
   - e540e3925's `Root-Cause:` names the in-place `os.WriteFile` in `configengine`, which this diff removes.
   - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: the added `TestSet` assertion tightens the test.
   - No stencil changes. No PATTERN changes are declared, and the diff makes none.

**Findings:** none.

Tool calls:
1. grep of `DrainFiles` and fsnotify/inotify in `internal/farmlisten`: to see whether the listener's file watch survives a rename. The manifest lacked `farmlisten`.
2. grep for mode assertions and symlink use in `configengine`/`configcli` tests: to check what the 0644→0600 change and the rename could break. Not in context.
3. grep of docs for in-place/truncate wording about config writes: to find stale descriptions. Not in context; the output was large and held nothing relevant.
4. Read of `internal/farmlisten/drain.go:76-125`: to confirm the watch is per directory and covers a file being replaced.
5. grep of `pattern/` and `PATTERN.md` for file modes, plus the list of other `AtomicWriteBytes` users: to judge whether the 0600 mode conflicts with a rule or with other config writers.
