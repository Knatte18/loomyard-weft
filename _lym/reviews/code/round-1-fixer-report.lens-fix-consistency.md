```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens, checking that the round's change set agrees with its surroundings.

1. LOW — `_lym/landing/summary.md`, "What changes", Autonomy toggle bullet: it still says the bar's level is read "through `hubgeom.Autonomy`", but the fix moved the bar to a different read.
   Evidence: the bullet reads "which prints the level the orch itself reads through `hubgeom.Autonomy`". `autonomyBarCmd` in `internal/beamcli/autonomytoggle.go` now calls `hubgeom.AutonomyQuietly(location, location.WorktreeName)`. The fixer edited other lines of the same bullet ("A level that cannot be read draws no toggle") and left this one.

2. LOW — `internal/beamcli/autonomytoggle.go`, `stepAutonomy`'s read-back error, its doc comment and the summary sentence on it: every mismatch is blamed on a local override, though a failed read also produces one.
   Evidence: the check is `if effective := hubgeom.Autonomy(...); effective != next`. `autonomyReadFailed` in `internal/hubgeom/autonomy.go` answers `AutonomyOff` for any failed read. A read that fails after a write of `true` or `full` therefore tells the operator to run `lym config beam --layer local --unset autonomy` when there may be no override. The doc says "So is a write the orch does not read, because a local override of the key wins over it." When `next` is off, a failed read passes as success. The unset command itself is supported: `dispatch` carries `--layer` into the `--unset` path.

3. LOW — `internal/reedengine/attach_test.go` file header against the added `TestClientsAtAnotherSize`: the header says "Every case drives AttachArgv entirely through TmuxCmd's execHook seam", and the new table calls the pure `clientsAtAnotherSize` without AttachArgv. The header was already loose at the merge base (`TestParseClientList` sits under the same text), and the fix widens that.

I found no other disagreement in what I checked: the verb help text, `beamcli/doc.go`, the `reedengine` bar, binding and panebin docs, the `docs/overview.md` additions, and the headers of the other moved tests that I saw.

Tool calls:
- grep for autonomy bar/step/toggle and "cannot be read…off" text across `internal`, `docs`, `cmd` and `pattern`: my context did not hold every twin of that wording.
- Test file headers, `autonomytoggle.go` help text and two test sites: those headers and the help text were not in my context in their changed form.
- grep for names of moved or removed tests and test files: cross-references outside the edited files were not in context.
- `git show` of the merge base's `generation_test.go` and `attach_test.go` headers, and the head of `smoke_staterecovery_test.go`: needed to tell stale-by-this-change from pre-existing text.
- `LookupAutonomy`, `autonomyReadFailed` and the `hubgeom/autonomy.go` header: to check what a failed read answers and logs.
- `configcli` `dispatch`: to check that the suggested `--layer local --unset` command can be run.

I created no throwaway repository.
