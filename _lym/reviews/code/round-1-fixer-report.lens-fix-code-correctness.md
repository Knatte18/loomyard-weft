```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

- **beamcli swaps:** each site now takes the template copy and then installs the replay. Nothing between the old and new positions reads the replay, so behaviour is unchanged. The `landingHub` helper and the `t.Setenv` non-parallel test keep their own order of operations.
- **boardengine `TestPush_BoardReplay`:**
  - Every subtest that copies a hub installs right after its copy: the first subtest, the Bolt sync/push subtest (after `CopyHub`), `AnEntryNotEnded…`, the loop body of `AnEndedEntryWritesNoRecord`, `AnUnreachableOrigin…`, and the three `PairPushesAgainstOriginsBoard` subtests.
  - The nested subtests of the sync/push subtest reuse that hub, so they run after its install.
  - The parent's body holds only declarations, with no replay read before a subtest installs.
- **boardengine `TestReconcileOrigin_OwnedElsewhere`:**
  - Every subtest that copies a hub installs after its copy: `newReconcileHub` (beam), the root-owned parent subtest and its children, the nil-`OwnerOf` subtest, the no-origin-head subtest, both run-scope-absent subtests and the Bolt replay subtest.
  - The `ownedByRoot`, `ownerOf`, `reconcile`, `assertOwnedElsewhere` and `reconcileAbsent` helpers are closures called only from those subtests, so none runs before an install.
  - The test at line 178 installs for itself and was not part of F1.
- **F2/F3:** these are comment-only changes. `lym loom lint-comments` passed on the final text, and the `go vet` on beamcli passed.
- **Red-check:** no assertion was added, moved or changed, so a red-check does not apply.

Throwaway repositories created: none.

Further tool calls: none, because my context already held every changed file and the gate output.
