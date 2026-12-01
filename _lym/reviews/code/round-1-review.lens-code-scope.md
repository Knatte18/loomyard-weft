```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the board entry's goal points, and each goal point back to the changes that build it.

**Decisions.** The decision record is the only answer key. It has no `Added after Discussion` entries, and its other sections are empty.
- **G1:** write config files atomically, through a temp file in the same directory and then a rename. This covers `configengine.Set` and the other writes in `internal/configengine` that used the same call.
- **G2:** the farm listener treats an empty or unparseable gate config as unreadable and keeps its last state.

**Per change**
- **C1:** every `os.WriteFile` on a config layer becomes `fsx.AtomicWriteBytes`. In `internal/configengine/set.go` that is `Set`, `Unset`, `setEntries` and `setSparse`. In `internal/configengine/edit.go` it is `scaffoldIfMissing`, the refusal restore in `Edit` and the empty-result restore in `EditPath`. This traces to G1.
- **C2:** the `internal/configengine/doc.go` paragraph and the new header line in `set.go` stating the replace-through-rename contract. These are forced by C1, since a doc that describes the write contract would otherwise be stale.
- **C3:** the `TestSet` doc line and its same-inode assertion in `internal/configengine/set_test.go`. This is forced by C1, as its test.
- **C4:** in `internal/gatecli/farm.go`, the drain check's reread moves into `rereadListenerConfig`, which now also treats an empty or whitespace-only file as unreadable. It adds the `strings` and `configengine` imports. This traces to G2. The unparseable case was already kept by the `LoadConfig` error branch before the diff, and it is still kept.
- **C5:** the new `internal/gatecli/doc.go` line about absent, empty, whitespace-only or unloadable gate configs keeping the last config. This is forced by C4, since the listener's documented drain causes would otherwise be stale.
- **C6:** `TestRereadListenerConfig` in `internal/gatecli/farm_test.go`. This is forced by C4, as its test.

**Per decision**
- **G1:** built by C1, with C2 and C3 forced by it. The grep of non-test `configengine` files found no `os.WriteFile`, `os.Create` or `OpenFile` left.
- **G2:** built by C4, with C5 and C6 forced by it.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and both goal points are built. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. My inherited context already held the diff pieces, the decision record, the board entry, the commit messages and the grep of the remaining write sites.
