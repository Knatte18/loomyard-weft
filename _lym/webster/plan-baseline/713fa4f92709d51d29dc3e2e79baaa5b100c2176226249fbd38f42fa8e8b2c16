# Card 11 — clone-flow

**Create:**
- `plan:internal/fabriccore#FieldCloneArgs` -> `const FieldCloneArgs Field = "clone_args"`
- `plan:internal/fabriccore#FieldCloneLayout` -> `const FieldCloneLayout Field = "clone_layout"`
- `plan:internal/fabriccore#FieldCloneHub` -> `const FieldCloneHub Field = "clone_hub"`
- `plan:internal/fabriccore#FieldCloneProbe` -> `const FieldCloneProbe Field = "clone_probe"`
- `plan:internal/fabriccore#FieldCloneSubpath` -> `const FieldCloneSubpath Field = "clone_subpath"`
- `plan:internal/fabriccore#FieldCloneCode` -> `const FieldCloneCode Field = "clone_code"`
- `plan:internal/fabriccore#FieldCloneBoardRecords` -> `const FieldCloneBoardRecords Field = "clone_board_records"`
- `plan:internal/fabriccore#FieldCloneAnchor` -> `const FieldCloneAnchor Field = "clone_anchor"`
- `plan:internal/fabriccore#FieldClonePrime` -> `const FieldClonePrime Field = "clone_prime"`
- `plan:internal/fabriccore#ActionHubReset` -> `const ActionHubReset ActionKind = "hub_reset"`
- `plan:internal/fabriccore#ActionHubCreate` -> `const ActionHubCreate ActionKind = "hub_create"`
- `plan:internal/fabriccore#ActionRepoClone` -> `const ActionRepoClone ActionKind = "repo_clone"`
- `plan:internal/fabriccore#ActionRecordsStoreInit` -> `const ActionRecordsStoreInit ActionKind = "records_store_init"`
- `plan:internal/fabriccore#ActionRecordsPrimary` -> `const ActionRecordsPrimary ActionKind = "records_primary"`
- `plan:internal/fabriccore#ActionBoardWorktree` -> `const ActionBoardWorktree ActionKind = "board_worktree"`
- `plan:internal/fabriccore#ActionScratchDir` -> `const ActionScratchDir ActionKind = "scratch_dir"`
- `plan:internal/fabriccore#ActionBindingWrite` -> `const ActionBindingWrite ActionKind = "binding_write"`
- `plan:internal/fabriccore#ActionShortnameWrite` -> `const ActionShortnameWrite ActionKind = "shortname_write"`
- `plan:internal/fabriccore#ActionHubTeardown` -> `const ActionHubTeardown ActionKind = "hub_teardown"`
- `plan:internal/fabriccore#CloneFacts` -> `type CloneFacts struct`
- `plan:internal/fabriccore#CloneRule` -> `func CloneRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#CloneOutcome` -> `type CloneOutcome struct`
- `plan:internal/fabriccore#CloneVerdict` -> `func CloneVerdict(snapshot Snapshot) CloneOutcome`
- `plan:internal/fabricengine#cloneSteps` -> `type cloneSteps struct`
- `plan:internal/fabricengine#runClone` -> `func runClone(cwd string, opts fabriclayout.CloneOptions) (fabriccore.Snapshot, *Mutations, error)`
- `plan:internal/fabricengine#CloneSnapshotForTest` -> `func CloneSnapshotForTest(cwd string, opts fabriclayout.CloneOptions) (fabriccore.Snapshot, CloneResult, error)`
- `plan:internal/fabriccore_test#TestCloneFlow` -> `func TestCloneFlow(t *testing.T)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#CloneHub`
- `internal/fabricengine#teardownHub`
- `internal/fabricengine_test#TestCloneHub_AnchorAdoptPath`
- `internal/fabricengine_test#TestCloneHub_StrictAbortRemovesHubOnFailure`
- `internal/fabricengine_test#TestCloneHub_RejectsUnusableSubpath`
- `internal/fabricengine_test#TestCloneHub_AnchorGuardHardErrors`
- `internal/fabricengine/doc.go`

**Delete:**
- `internal/fabricengine#TestCloneHub_DiscardWorkWithoutResetIsRefused`

**Uses:**
- `plan:internal/fabriccore#CloneResetCommand`
- `plan:internal/fabriccore#ExistingHubRefusal`
- `plan:internal/fabriccore#ResolveShortname`
- `plan:internal/fabriccore#AdoptRecordedAnchor`
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabricengine#runRule`
- `internal/fabricengine#checkResetTarget`
- `internal/fabricengine#resetHub`
- `internal/fabricengine#checkSubpathBeforeReset`
- `internal/fabricengine#cloneRepo`
- `internal/fabricengine#initRecordsStore`
- `internal/fabricengine#suffixWeftPrimaryBranch`
- `internal/fabricengine#refuseUncheckedOutWarpClone`
- `internal/fabricengine#checkedOutBranch`
- `internal/fabricengine#readJoinedBoardRecords`
- `internal/fabricengine#regenerateAfterVerb`
- `internal/fabricengine#WriteShortname`

**Intent:** Run `CloneHub` as one core flow through `runRule`: its argument refusals, the phases it reads origin and the existing hub in, its action order, and its teardown of a half-built hub as the inverse action list (D2, D3, D4, D6).
`CloneHub`'s signature, reads, errors, mutation entries and result stay as today (D5).

`CloneFacts`, the snapshot's new `Clone` field, holds the handed cwd and options and, per field, with each read's error kept:
`FieldCloneArgs` (`PhasePreLock`): whether cwd is an existing directory, and the requested subpath's validation;
`FieldCloneLayout` (`PhaseOrigin`, one-URL clones only): `readOriginLayout` and `refuseOneURLClone`'s answer;
`FieldCloneHub`: the derived name and hub path, whether the hub stands, and, when it stands, whether it is complete, its work (`hubWorkOriginLacks`) and, under `--reset` in the two-argument and one-repository forms only, `checkResetTarget`'s answer, as `clone.go:428-431` and `467-470` read it; the one-argument form asks no reset target in this field, and its reset-target refusal still comes through `resetHub`, which calls `checkResetTarget` first (`clone.go:937-938`), in `ActionHubReset`'s runner, as today;
`FieldCloneProbe` (`PhaseOrigin`, unless a one-repository clone): `probeWeftBinding`'s binding, shortname and old-order facts, and the supplied shortname's validation;
`FieldCloneSubpath` (`PhaseOrigin`, a `--reset` with an explicit subpath over a standing hub, not single-repo): `checkSubpathBeforeReset`'s answer;
`FieldCloneCode`, read after the code clone: `refuseUncheckedOutWarpClone`'s answer and `checkedOutBranch`;
`FieldCloneBoardRecords` (a join only): `readJoinedBoardRecords`;
`FieldCloneAnchor`: the prime records worktree's committed marker, a stale marker on the board, and whether the requested subpath is a directory of the code clone;
`FieldClonePrime`, read after the binding and shortname writes: `lymcwd.Resolve` of the prime at the anchor, whose failure answers `ActionHubTeardown` as today's `clone.go:721-724` does.

`CloneRule` asks and refuses in today's order, two-argument, one-repository and one-argument forms each in their own: the directory, an empty records URL, `--discard-work` without `--reset`, the subpath, the single-repo URL and shortname refusals, the layout refusals, a name that cannot be derived from the URL in each form, the hub-exists refusal (card 10's `ExistingHubRefusal`) or the reset target's, the probe's binding refusals, the shortname refusal (card 10's `ResolveShortname`), the bootstrap guard and the subpath before the reset.
A stop whose today's text names no way forward, such as "weft URL is required" and "could not derive repo name from …", ends the flow as a stop kind in the facts that `CloneVerdict` maps to today's error, not as a `*Refusal` (the overview's "Stops that name no way forward").
It then lists `ActionHubReset` under `--reset`, `ActionHubCreate`, whose runner is `createExclusiveDir` and keeps the token; `ActionRepoClone` of the code store, `ActionHookInstall` (whose runner logs a failure and returns nil, as today), `ActionRecordsStoreInit` or `ActionRepoClone` of the records store, `ActionRecordsPrimary`, today's suffixed branch with the prime records key in a one-repository hub, `ActionBoardWorktree`, `ActionExcludeWrite` of the board, `ActionScratchDir`; in a one-repository hub the board's records read and the binding and shortname resolution; the anchor read, then the adopt or `ActionAnchorMarkerCommit`; `ActionBindingWrite` and `ActionShortnameWrite` when the clone determined them.
A refusal, a stop, a failed read or a failed action after the hub's creation answers `ActionHubTeardown` (`Path` the hub), whose runner is `teardownHub` with the creation token; a failed teardown makes the error name the residual hub, as today.
A read after the hub's creation keeps its error in the facts and returns none to `runRule`, whose phase case returns a read error that is not a transport failure at once, with no teardown (`internal/fabricengine/executor.go`).
`ActionHubTeardown`'s runner hands `teardownHub` a cause that is never nil, since with nil it returns nil on success and formats `%!w(<nil>)` on failure (`clone.go`'s `teardownHub`):
the error of the first action whose outcome is not done, set once by a wrapper around each runner and never overwritten by the teardown's;
or the refusal's;
or the error of a failed read after the hub's creation, kept in the facts, or of a stop after it, which `cloneSteps` maps from the stop kind through the mapping `CloneVerdict` uses, each with today's text and identity:
`refuseUncheckedOutWarpClone`'s and `checkedOutBranch`'s, `readJoinedBoardRecords`', the one-repository binding and shortname resolution's (an `errors.Is` match on `ErrWarpBindingMismatch` still holds), the anchor adopt's (card 10's `AdoptRecordedAnchor`), the stale marker's, the subpath that is no directory, and the prime resolve's `resolve prime layout at %s: %w`.
So the clone returns today's error on every exit after the hub's creation.
`CloneVerdict` returns the error and the result's fields, including whether a single-repo clone carries the seed mark; `CloneHub` regenerates the hub workspace file at the prime `FieldClonePrime` resolved and returns today's `CloneResult`.
`cloneSteps` keeps the token `ActionHubCreate`'s runner got from `createExclusiveDir`, and `CloneHub` builds `cloneSeed.hubTok` from it, so `AbandonSeededClone` presents the creating call's token to `destroy.go` as today.
`runClone` drives the flow with `cloneSteps`; `CloneSnapshotForTest`, in `export_test.go`, returns its snapshot with the result.

**Tests.**
`TestCloneFlow` (tier0, parallel) walks each argument refusal in order, the underivable name in each form, each form's phase order, the probe and subpath fields asked only where today's code reads them, each hub refusal, a one-argument `--reset` clone that asks no reset target, the action order of a two-repository clone, a join and a seed, the adopt and create anchor paths, the stale marker refusal, a failure at each action after the hub's creation answering the teardown, a failed prime resolve answering the teardown, a failed read after the hub's creation (`FieldCloneCode`) and a stop after it (the stale marker) each answering the teardown with the kept error as its cause, and the verdict's seed mark.
It adds about 0.1 seconds to a tier0 run.
`TestCloneHub_AnchorAdoptPath` is the flow's seam test: one case runs through `CloneSnapshotForTest` and asserts the phases read, the facts read on real remotes, the actions run, and the clone's printed mutation entries as a literal list, written against today's code (D4, D5).
`TestCloneHub_StrictAbortRemovesHubOnFailure` keeps the teardown on a real hub through `destroy.go` with the creation token, and asserts the mutation entries of the failed clone as a literal list.
`TestCloneHub_RejectsUnusableSubpath` and `TestCloneHub_AnchorGuardHardErrors` keep one case each that pins the subpath's validation on real remotes; their other cases are the argument and anchor rows.
`TestCloneHub_DiscardWorkWithoutResetIsRefused` is deleted: the discard-work row holds it, and `TestCloneHub_ResetRefusalKeepsExistingHub` keeps the hub left untouched on a real hub.
Kept, each alone guarding a read or an effect: the `TestCloneHub_*` remote and reset tests, `TestCloneHub_OneURLRefusals`, `TestCloneHub_RefusesAParentDirectoryThatIsNotThere`, the empty-remote tests, `TestCloneOneURL_JoinsTheNamespacedHub`, `TestCloneSingleRepo_*`, the shortname and binding clone tests, `TestResetHub_*` and `TestDeriveWarpName`.

`internal/fabriccore/doc.go` gains: the flow of a clone, which refuses its arguments before anything is fetched, reads origin only when a refusal or the hub's name needs it, makes the hub, and tears down a half-built hub on a failure.
`internal/fabricengine/doc.go`'s account of the clone's teardown names the inverse action.

**ImpactSummary:** `CloneHub` runs as one core flow with its teardown as an inverse action; its callers in fabriccli see the same result and errors, and one tier0 test and two tier1 cases give way to rows.

**Commit:** 11: fabric: run the clone as a core flow with its teardown as the inverse action
