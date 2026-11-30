```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits. What each card's change forces outside the members it names.

- **BLOCKING**, Card 6, re-signing `withoutFinalizeEntered`. The card re-signs `internal/fabricengine#withoutFinalizeEntered` to return `(EndedSet, error)` and says `replayWeft` and `replayBolt` are "its only callers". A third caller exists: `internal/fabricengine/originreconcilemoves.go:607` (`return withoutFinalizeEntered(l, ended), nil`). No card lists it, so the build breaks at card 6. This is `caller-uncovered`. The fix is to add the member that encloses line 607 to card 6's Edit list and decide how that reconcile read handles the new seam refusal. Evidence: `originreconcilemoves.go:600-607`.

- **MEDIUM**, Card 4, the claim that one struct per setter means every field is supplied. Card 4 says "a process that installs the struct supplies every field". Two test installs fill only some fields:
  - `internal/fabricengine/pushdeferral_integration_test.go:65` (`installRunRecordPaths`) fills `RunsRoot`, `Reserved`, `StatusFile` and `TreeStatusRel`.
  - `internal/fabricengine/takeoverrun_integration_test.go:49` fills only `TreeStatusRel`.

  After cards 6 and 7, `RunDirRel`, `RunsRootRel` and `SelfRunID` are read on the installed struct. Under those installs they are nil funcs, which panic, or an empty string, which silently gives a wrong path. `RefuseUnsupplied` only checks that the pointer is set, so it does not catch this. Neither card lists these two install sites, and the claim is false. The fix is to fill the new fields in both installs, or to word the claim with the partial installs as the exception.

- **LOW**, Card 7, moving `IsSeedCommit`.
  - After the move, the file comment at `internal/fabricengine/stencilcommit.go:2` still says the file declares "the test for a droppable seed commit". No card lists it.
  - Deleting `internal/fabricengine#TestSeedCommitSignature` leaves `internal/fabricengine/seedsignature_test.go` (57 lines) holding only that test, so the file should go whole. The card names only the member. Evidence: `seedsignature_test.go:53`.

- **LOW**, Card 5, shed imports left in fabric test code. `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs` stays in `internal/fabricengine/codetipsettle_integration_test.go`. The card does not say whether the file's remaining `shedrun` and `shedengine` uses go with the deleted test (`codetipsettle_integration_test.go:98`, `:128`). If any use sits outside the deleted members, D12's bar on importing a cut module in a fabric test file is broken and no card lists the edit. Evidence: `codetipsettle_integration_test.go:98,128`.

- **LOW**, Card 5, the `ActionCommit` field contract. The card has `ActionCommit` carry `Ref` (the previous transition's code tip). `internal/fabriccore/action.go:115-168` says "Each kind's comment names the fields of an action that the kind reads, and it reads no other", and `ActionCommit`'s comment names Store, Path, Paths and Message. The forced edit to that comment, `internal/fabriccore#ActionCommit`, is not listed. The alternative is to carry the tip in a field the kind already reads.

Calls made:
1. A batched grep for the deleted engine names, stencil and seed-commit mentions, partial seam-struct installs, package clauses and fabriccore test helpers. The pre-read held no caller list for the unexported replay members, and no package clauses.
2. `lym quarry resolve` on the cards' existing glyphs: output filter failed. My context held no quarry answers for the plan's glyphs.
3. `lym quarry resolve` again with a working filter, which reported every one found. Same reason.
4. A spot quarry check plus `pushdeferral_integration_test.go:55-80`. I needed the shape of quarry's output and that test's partial seam install.
5. `doc.go:718-760` and a grep for tests enumerating action kinds or fields. I needed to know whether new kinds or fields must be registered in a list.
6. A grep of shed uses in the two edited test files, plus `originreconcilemoves.go:600-610`. I needed to confirm the third `withoutFinalizeEntered` caller and the shed imports that remain.
