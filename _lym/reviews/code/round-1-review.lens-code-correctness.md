```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run**

- `isFrictionNote`, empty `FrictionDir` (standalone mode): returns false with no error. Correct.
- `isFrictionNote`, a relative path `_lym/loom/friction/webster-master.md` under the `_lym` link, in a hub whose anchor is a subdirectory. `FrictionDir` is `AnchorPath/_lym/loom/friction` (`loomengine/config.go:300`, `:352`), and `PaneCwd` is also `AnchorPath`. `CanonicalPath` resolves both through the same link, so the result is true. Correct.
- `isFrictionNote`, a path in the archive sibling `_lym/loom/friction-20261128/x.md`: `filepath.Rel` gives `../friction-…`, so `PathWithin` returns false. There is no prefix collision. Correct.
- `isFrictionNote`, the friction directory itself as the path: `PathWithin` returns true for `rel == "."`, so the directory counts as a note. This only happens if a finding names the directory. Borderline, not raised.
- `isFrictionNote`, a missing friction directory or a missing note: `CanonicalPath` re-joins the tail, so the comparison holds. Correct.
- `isFrictionNote`, a non-note file under the directory (`friction/note.tmp`, `friction/sub/x`): kept as a note. That matches the directory-scoped design. Not raised.
- `isFrictionNote`, `EvalSymlinks` failure: the error is wrapped and returned, and both callers propagate it. Correct.
- `splitRecordsSidePaths`, changed friction note: dropped from `changed`, so accept-audit clears it. Correct.
- `splitRecordsSidePaths`, changed non-friction records path: lands in `changed`. Correct.
- `splitRecordsSidePaths`, clean path: dropped. Not on the records side: goes to `rest`. Correct.
- `splitRecordsSidePaths`, `isFrictionNote` error: returns `nil, nil, err`, and `AcceptPendingAudit` returns it before mutating state. Correct.
- `pendingPathsWayForward`, mixed finding with a friction note and another changed records path: the note gets `noteKeptFriction`, the other path gets `noteChangedRecords`, and the restore step names only the other path. This matches the accept-audit refusal at `auditledger.go:174`. Correct.
- `pendingPathsWayForward`, only friction notes: steps are accept-audit then the reentry step. No restore and no `rm`. Correct.
- `pendingPathsWayForward`, friction note with no `MasterRecordsBase`: `recordsSideStatus` gives `onRecords=false`, so the path goes to `tracked`, is uncheckable, and takes the reset route. That matches accept-audit, which refuses it toward reset. Correct.
- Run-exit caller (`runlevel.go:1149`): state is saved before `pendingFindingsText`, so an `isFrictionNote` error leaves the finding pending and returns the error. This is the same as before the diff. Correct.
- Deleted committed friction note (the `DeletedAfterTheBase` shape with `frictionDir` set): wrong, see F1.

**Findings**

1. F1, MEDIUM, design. Location: `internal/websterengine/findingtext.go:238-243` and `internal/websterengine/runlevel.go:1313-1320`.
   - A friction note that the base commit holds and that is now deleted counts as "changed" in `recordsSideStatus`: the worktree blob is absent and the base blob is present (`findingtext.go:206-216`).
   - The new friction branch then keeps the deletion "as written": accept-audit clears it, and the way forward offers no restore.
   - For this case the restore re-creates the note and deletes nothing. The rationale in `noteKeptFriction` (`findingtext.go:39-41`), "the restore would delete a note the base commit lacks", does not hold here.
   - So the change suppresses the one non-destructive recovery, and it silently accepts a session deleting a note that existed before Master spawned. That is the loss of a friction note the entry exists to prevent.
   - The note text `a friction note changed since Master spawned, kept as written` also misdescribes a deletion.
   - The acceptance help text "never restore it" (`internal/webstercli/acceptaudit.go`) has the same problem.
   - Evidence: `findingtext.go:177-217` (`now != then` when the worktree file is absent), `findingtext.go:238-243`, and the test row `DeletedAfterTheBase` at `suspect_test.go:503`, which sets no `frictionDir`.

Tool calls:
- grep of `LoomDurableDirRel` and `frictionDirName` in `internal/loomengine`: confirms `FrictionDir` resolves under the same anchor as `PaneCwd`. My context only held `LoomDurableDir`'s join, not the relative segments.
