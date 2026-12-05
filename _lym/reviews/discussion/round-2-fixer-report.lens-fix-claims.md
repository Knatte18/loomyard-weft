```yaml
lens: fix-claims
outcome: reported
```

Task: check every code claim the fix added against the code at HEAD.

no findings

The claims I checked hold at HEAD:
- **`""` stays a set empty status:** `MergeTasks` patches an existing kept note through `ApplyPatch` (`internal/boardengine/store.go:1241`). That function JSON-encodes a `""` status into a non-nil `*string`, and the `omitempty` tag on `Status` drops only a nil pointer.
- **No validation clears or refuses it:** neither `validateUpsertFields` nor `normalizeTask` touches status.
- **`applyDraftRule` drafts it:** `IsEmptyStatus` counts both nil and `""` as empty (`internal/boardengine/draft.go:13-14`). A slug the write did not pass as released, whose loaded kind is note, gets `draft` (`draft.go:34-45`).
- **A set `draft` status stays draft,** because it is not empty.
- **A create write that names no status reads as a release:** the kept note's loaded status is nil and nothing sets it.
- **A merge can carry a removed note's live project onto the task:** `store.go:1258-1262`.
- **`Triage.Level` is the dobby's own worktree level** (`internal/dobbyengine/triage.go:36-37`), while `postTriage` posts one line per note chain level (`triage.go:315-329`).
- **Clearing a note from the held set lets the next line list it:** `postTriage` skips only held notes (`triage.go:302`), and `advanceTriage` never puts a note that is in the seen set back into the held set (`triage.go:183`).

No throwaway repositories created.

Tool calls:
- Grepped status handling in `internal/boardengine` and the `MergeTasks` and `UpsertTask` status paths: my context had `ApplyPatch` but not the merge path that reaches it.
- Read `MergeTasks` (`store.go:1190-1250`) and the rest of its body: to confirm the kept note is patched through `ApplyPatch` and what the merge does with status.
- Grepped `validateUpsertFields` and other `IsEmptyStatus` users: to confirm no validation clears or refuses a `""` status.
