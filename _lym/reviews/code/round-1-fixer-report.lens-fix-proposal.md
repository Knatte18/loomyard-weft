```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the changes the review proposed for F1 and F2.

**LOW: F1, "first time for its entry" docs are now stale**

- **Changed behaviour:** `firstPassExited` now clears `BoardSynced` on an unclaimed exit other than 83. The review's `fix` updated only the `BoardSynced` doc.
- **Concrete case:** the exits run 83, covered, 83. The second 83 for the same unchanged entry now syncs again and is not refused. The new third run of the deferred-push subtest asserts this.
- **Text that still says otherwise:**
  - `internal/dobbyengine/doc.go:141`: "no refused start the first time for its entry".
  - `internal/dobbyengine/starts.go`, `firstPassExited` doc: "the first time for the entry".
  - `internal/dobbyengine/starts.go`, `syncBoardForStart` doc: "or it synced already for an earlier such exit of the same entry".
- **Also stale:**
  - The sentence in `internal/dobbyengine/state.go` above the added one, "A second such exit of the same entry is then a refused start", is unqualified and reads against the new "It holds only until...".
  - The subtest name in `starts_test.go`, "and a second such exit is a refused start", now holds only for a second exit in a row.

The behaviour of F1's change holds in the other cases I traced: a spawn or admission error before the retry, a claimed pass, exit 0 and a failed state write.

F2: no findings. The reworded doc matches `passExitCode` (`internal/battencli/drive.go:145-150`).

Tool calls:
1. `grep` around `PassExitBoardPushDeferred` in `dobbyengine/doc.go`, `geometry.go` and `battencli/drive.go`: my context had only single matching lines from `doc.go` and `drive.go`, without their surroundings.

No throwaway repositories created.
