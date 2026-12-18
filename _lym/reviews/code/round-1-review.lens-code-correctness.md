```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's changed functions and branches through the code-correctness lens, running each one by hand on a concrete case.

**Per function or branch: the case run, and whether it is correct**

- `normalizeTouches` (touches.go): inputs `[" internal/board/ ", "./docs", "internal/board"]`, `[]`, `["."]`, `["/etc"]`, `["internal/../../x"]`, `[" "]`, `["a:b"]`, and `"touches":[]` on an existing entry. Cleaned, deduplicated and refused as documented, and `[]` stores nil. `["."]` is stored and later overlaps every path. Correct.
- `pathUnder`: (`internal/boardcli`, `internal/board`) gives false; (`internal/board/x.go`, `internal/board`) gives true; (any path, `.`) gives true. Correct.
- `ExpectedOverlap`: both sides empty compares labels; one side empty compares labels; both sides set with no overlap returns `Overlap{}` and falls back to no labels; a duplicate label is added once. Correct.
- `ModuleLabels`: a nil `Labels` gives an empty result; type labels are removed from a clone. Correct.
- `Board.expectedPaths`: `runPaths` nil gives the touches; a run status whose reader returns nil caches nil and falls back to the touches; a second call for the same slug does not read again. A plain status gives the touches. Correct.
- `addedSiblings`: X has touches and Y has run paths but no touches, so `Unpathed` is computed from Y's run paths and stays empty, giving a paths notice. A pair found from both sides merges its deps and keeps the first orientation's Paths and Unpathed. A pair with a shared dependency but paths apart is skipped. Correct.
- `siblingNotice`: one unpathed task gives `"Y" records no touches`; two give `"N" and "Y" record no touches`. A label pair never has an empty `Unpathed`, because the label branch runs only when one side has no paths. Correct.
- `runPathsReader`: nil location returns nil; a missing worktree directory returns nil and falls back to the touches; `ResolveWorktree` failing returns nil. Correct as documented, but every error is dropped without a trace (finding 2).
- `branchChangedPaths`: missing origin record, unresolvable parent ref, and base equal to head each return nil. A weft that holds a record but has lost its lock directory makes `ReadOriginFor` return an error naming `lym fabric reconcile`, and that error is discarded (finding 2). Renames: `diffNames` and `ChangedPathsBothSides` both pass `DiffQuery{}` to `gitrepo`, so rename handling is the same as the both-sides reader. Correct.
- `planTargetDirs`: no plan directory or a plan that fails to parse gives nil, while the branch paths are still returned (a partial set, as documented). A root target `.` is dropped. `isFile` joins to `peer.WorktreePath()`, the root the existing `CardTargetDirs` callers use (`targetdirs.go:128`, `worktreeFile`), so these paths share a base with the git diff paths. Correct.
- `depsCommand` and PersistentPreRunE: `lym board deps` skips the pre-run and prints the group help; `lym board deps audit` goes through the pre-run, so `board()` is set. Correct.
- `PathFreeLinks`: dependencies on another hub's entry, a missing slug, a done task, an abandoned task, an unpathed side, and a run with run paths (as in the test's `ran` row) are each handled as documented. Correct.
- `planOffers`: a draft task with no touches against a running task with run paths takes the label fallback, because the draft has no paths. Matches the rule. Correct.
- `triageNotes` (beamcli): a note with touches against a running task with no touches gives a label-only wait. The run's paths are never read, as the doc comment says. This is internally consistent; whether it meets the record's Design is for the scope and affected-set lenses.
- `releaseWaits` (triageagent): two notes with no touches and no module labels produce no wait, as before; two notes with touches apart produce no wait. Correct.
- `judgeTriageCreate`: a touches change on the created task is allowed. Correct.
- `judgeTriageRelease`: a touches change on a draft is allowed. A touches change on a task that is no longer a draft is refused with a message about depends_on (finding 1).
- Replay field, `cloneTasks`, `checkProjectFields`, `UpsertPayloadKeys`: a project with touches is refused with "drop the touches field"; a task with touches converted to a project is refused the same way. The replay table compares nil and empty as equal. Correct.
- `checkRunLocks` and `scopeChanged` (not in the diff, one hop away): touches are not compared, so a run-held task accepts a touches write. The draft-offer stencil's instruction to set touches on a running task therefore goes through. Correct.

**Findings**

1. LOW, consistency, `internal/boardengine/triageguard.go:241-243`. A triage strand's touches change on a task that is no longer a draft is refused as "cannot change the depends_on of %q". The refusal names the wrong field. Evidence: `case "depends_on", TouchesKey:` shares the depends_on-only message (diff piece 007, lines 36-40).

2. LOW, design, `internal/boardcli/touches.go:261-301`. `runPathsReader` and `branchChangedPaths` discard every read error with no log. This covers a corrupt origin record, a weft missing its lock directory (`ReadOriginFor` returns an error naming `lym fabric reconcile`, `internal/fabricengine/origin.go:242`), and git failures. A broken pair then falls back to touches or labels, and nothing shows why. Evidence: each `if err != nil { return nil }` in diff piece 005, lines 267-300.

Outside my lens, noted only: the `scopeChanged` doc comment (`internal/boardengine/runlock.go:224-227`) lists the fields it never compares, and Touches is now one of them without being listed. The affected-set lens owns that.

Tool calls:
- grep of runlock, `CardTargetDirs` callers and `WorktreePath` callers: needed the run-lock field judgment and the root that plan targets are relative to, which the manifest lacked.
- grep of `worktreeFile` and the `runlock.go` function index: needed the `isFile` root of the existing callers and where the lock judges fields.
- Read of `runlock.go` lines 60-255: needed `checkRunLocks` and `scopeChanged` to confirm that a touches write passes on a run-held task.

I created no throwaway repositories.
