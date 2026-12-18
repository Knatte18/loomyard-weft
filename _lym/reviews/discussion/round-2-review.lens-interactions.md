```yaml
lens: interactions
outcome: reported
```

The interactions lens checked the decision pairs and the criteria against each decision. It found no pair where one decision undoes, outruns or contradicts another.

Pairs checked:
- D1 × D2: held. D2 only adds a mark to `hubforge.Shape`, and D1's registration path, `Registration.Key` keying the slot, carries a one-repository base unchanged (`internal/hubforge/template.go:135-150`).
- D2 × D3: held. `internal/fabricengine/broadsquash_test.go:39` takes `CloneSecond` on `newBroadOneRepoHub`'s hub. Once that hub becomes a copy of a one-repository template, `CloneSecond` still clones from the copy's `CodeBare` and `RecordsBare`. The two are equal on a one-repository hub, so it makes a one-URL clone as today (`internal/hubforge/hub.go:347,353`).
- D2 × D4: held. Two callers share the one-repository start hub with no pair, `broadsquash_test.go:39` and `broadarchiveexpiry_test.go:55`, so D4's two-copy floor admits a registration on that base.
- D2 × D5: held. A one-repository shape gets no shared form: `SharedHub` refuses it by name, and D5 gives registrations none.
- D2 fold × D2 bound (two-origin copies run the same git commands as today): held. Only the one-repository path needs the upstream-following fold. The copy can tell the hub kind from `CodeBare == RecordsBare` without running another process.
- D2 × Constraint (push-refspec fact) × the D1, D2 criterion: held. The criterion asserts that origin's `refs/heads/main` stays at the code commit, which is the fact's failure mode.
- D3 × D4 × Scope × D9 × criteria: held. No second-clone work remains in Scope, D9 or the criteria. The D3 Review criterion matches D3.
- D4 × D7 allowance: held. "The tests whose hub D4 leaves built per test" points at D4's floor consistently.
- D5 × D8: held. Routing every copy through one package helper keeps every writer on its own copy.
- D8 × D4 (build functions call the existing add helper): held. `addBroadPair` and `addBroadPairWith` take `*testing.T` today and call only `hubforge.AddPairWith` and `lymcwd.ResolveWorktree` (`internal/fabricengine/broadrig_test.go:115-129`). Widened to `testing.TB`, as D8 says, neither call reaches Cleanup, TempDir or Setenv, which a template build refuses (`template.go:354-374`).
- D8 × D7 (part 1's cap reading with the cap lowered to 1, then restored): held. It leaves no net change and falls between the runs, which already measure the part's change.
- D6 × D7: held. Each part lands before the next starts, so the next part's before run stands on a base that holds the earlier part.
- D6 × D9: held. Parts 1 to 3 each make the study's outcome update and part 4 makes the `acted-on` one, as D9 and its second Review criterion say.
- D7 × the D2 `internal/battencli` criterion: held. Part 1 measures `internal/battencli` on one base with the same `--no-carry` command. Part 3 later measures it again against its own before run, so the two figures don't mix.
- D7 × the "no `lym gate baseline raise`" criterion × D8 ("a cap never rises"): held. They constrain different state, and neither relaxes the other.
- D7 miss allowance × D9's `acted-on` in part 4: held. A package that fails D7 fails its part's criterion, so part 4 cannot land and mark the study acted on while a package's target is unmet.

Findings: none.

Throwaway repositories created: none.

Tool calls:
1. One Bash call read `internal/fabricengine/broadrig_test.go:113-140` (the `addBroadPair` and `addBroadPairWith` bodies) and `hubforge.CloneSecond` with `cloneHub`'s head in `internal/hubforge/hub.go`. My context had only the helpers' names and the `newBroadHub` and `newBroadOneRepoHub` bodies, not what the add helpers call or how `CloneSecond` clones a one-repository hub.
