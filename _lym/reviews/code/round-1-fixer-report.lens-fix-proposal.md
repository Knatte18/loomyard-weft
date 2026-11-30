```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the proposals the fix carried out. All paths are under `internal/`.

**MEDIUM: F1 deletion of `TestAdd_FromParentPair`'s `UnknownParent` and `DetachedParent` rows** (`fabricengine/addparent_integration_test.go`)
- No engine or command-layer test now shows an add with `--parent` returning the parent refusal.
- The named holder, `TestAddPreflightRules/Parent`, feeds made-up facts. The engine builds those facts and returns the refusal itself (`fabricengine/addparent.go` `resolveAddParent`, `RefuseAddParent` calls).
- The two remaining refusal rows (empty marker, move record) never pass through that refusal. A grep for its texts across the other test files found nothing outside `fabriccore`.
- Breaking `facts.Found`, `facts.DetachedOrUnborn` or the `return addParent{}, refusal` therefore fails nothing. This is the same gap F5 raised for core rows standing in for engine mappings, and F1's proposal was to cut rules held twice.

**MEDIUM: F1 deletion of the empty-own-marker and move-record subtests of `TestCheckout_RefusesAnotherAnchor`** (`fabricengine/checkout_anchor_integration_test.go`)
- The trailer says `TestCheckoutFlow` rows hold both refusals. Those rows set `EmptyMarker` and `MoveRecord` to made-up errors.
- The engine's reading of the marker and the move record for a checkout now has no hub test. The other `Checkout(` tests cover anchor change, merge-in-progress and success paths. The grep found no checkout test that writes a move record or empties a marker.
- Dropping either read from checkout would let a checkout switch branches mid-anchor-move with every test green.

**LOW: F1 item (3), the `UnderivableName*` rows** (`fabriccore/cloneflow_test.go`)
- The review's proposal was wrong that the two lists were duplicates. The flow rows asserted that `CloneRule` answers with no actions. The `Cause*` rows assert only `CloneVerdict(...).Err`.
- A rule that listed `ActionHubCreate` for an empty name would now pass.
- The trailer ("the Cause rows hold the same three snapshots") has the same snapshots but not the same assertion.
- The smallest repair is to restore the three flow rows, or one of them.

**No other findings from this lens**
- F2: `executor.go` returns a rule's refusal as the same `*fabriccore.Refusal` value the new `createHub` path returns, and a failed create still ends with no teardown.
- F9: `IsEarlierLayoutLockFile` answers the same as the old differencing for every entry.
- F1, real-`_lym` refusal: it is still held by `dotlymjunction_integration_test.go`.

Tool calls:
1. Grep of test files for parent-refusal texts, checkout guard errors, and the real-directory, detach and pair-not-found assertions. My context lacked the repository-wide holders.
2. Grep of `executor.go`, `Refusal.Error`, `resolveAddParent` and `Checkout(` callers in tests. My context lacked these sources.
