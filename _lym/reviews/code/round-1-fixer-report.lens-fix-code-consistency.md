```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 and F2 change set.

Unchecked sets: none. I searched F1's set (writers, readers and docs of `BoardSynced` and exit 83) and F2's set (docs naming the catch-up exit codes).

**Findings**

1. **LOW**. Changed behaviour: the clear in `firstPassExited` and the new `StartState.BoardSynced` sentence. Three sibling docs still say the sync is answered once per entry.
   - `internal/dobbyengine/doc.go:141`: "A first pass that exits PassExitBoardPushDeferred is no refused start the first time for its entry".
   - `internal/dobbyengine/starts.go`, `firstPassExited` doc: "Nor is a pass whose catch-up's board push a held lock deferred, the first time for the entry".
   - `internal/dobbyengine/starts.go`, `syncBoardForStart` doc: "or it synced already for an earlier such exit of the same entry".

   After the fix, a deferred exit that follows an exit of another kind syncs again. All three should say the refusal is for a second such exit in a row. The `state.go` line "A second such exit of the same entry is then a refused start." has the same wording, though the added sentence after it qualifies it.

2. **LOW**. Changed assertions in `internal/dobbyengine/starts_test.go`: the subtest name still ends "and a second such exit is a refused start". The script is now deferred, covered, deferred, deferred, so the second deferred exit is not refused; only a second one in a row is.

F2 agrees with `passExitCode` and its doc in `drive.go`, with `geometry.go` and with the dobby's `doc.go`: no finding.

**Tool calls**
- Read the two `doc.go` passages on the exit codes: my context held only grep hits for them.
- Searched `internal` for other docs naming the catch-up exit codes: the earlier grep matched only a few phrases.
- Read the `passExitCode` doc and body in `drive.go` and searched the markdown files: neither was in my context.

No throwaway repositories created.
