# Card 9 — checkout-flow

**Create:**
- `plan:internal/fabriccore#FieldCheckoutGuards` -> `const FieldCheckoutGuards Field = "checkout_guards"`
- `plan:internal/fabriccore#FieldCheckoutTarget` -> `const FieldCheckoutTarget Field = "checkout_target"`
- `plan:internal/fabriccore#FieldCheckoutBranches` -> `const FieldCheckoutBranches Field = "checkout_branches"`
- `plan:internal/fabriccore#ActionCodeSwitch` -> `const ActionCodeSwitch ActionKind = "code_switch"`
- `plan:internal/fabriccore#ActionRecordsSwitch` -> `const ActionRecordsSwitch ActionKind = "records_switch"`
- `plan:internal/fabriccore#ActionCorrespondenceRefresh` -> `const ActionCorrespondenceRefresh ActionKind = "correspondence_refresh"`
- `plan:internal/fabriccore#CheckoutFacts` -> `type CheckoutFacts struct`
- `plan:internal/fabriccore#CheckoutRule` -> `func CheckoutRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#CheckoutVerdict` -> `func CheckoutVerdict(snapshot Snapshot) (regenerate bool, refreshFailed bool)`
- `plan:internal/fabriccore#CheckoutPaths` -> `func CheckoutPaths(root string, changed, untracked []string) (relChanged, sortedUntracked []string)`
- `plan:internal/fabricengine#checkoutSteps` -> `type checkoutSteps struct`
- `plan:internal/fabricengine#Topology.runCheckout` -> `func (t *Topology) runCheckout(rec *Mutations, l *lymcwd.Location, branch string) (fabriccore.Snapshot, error)`
- `plan:internal/fabricengine#CheckoutSnapshotForTest` -> `func CheckoutSnapshotForTest(t *Topology, l *lymcwd.Location, branch string) (fabriccore.Snapshot, fabriclayout.CheckoutResult, error)`
- `plan:internal/fabriccore_test#TestCheckoutFlow` -> `func TestCheckoutFlow(t *testing.T)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Topology.Checkout`
- `internal/fabricengine#refuseTargetAnchorChange`
- `internal/fabricengine#readCheckoutState`
- `internal/fabricengine_test#TestCheckout_RefusesAnotherAnchor`
- `internal/fabricengine_test#TestCheckout_FailureDeletesWeftBranchAdoptedFromOrigin`

**Delete:**
- `internal/fabricengine#Topology.switchOrForkWeft`
- `internal/fabricengine#Topology.rollbackSwitch`

**Uses:**
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabricengine#runRule`
- `internal/fabricengine#resolveWeftBranch`
- `internal/fabricengine#targetWeftTip`
- `internal/fabricengine#deleteBranch`
- `internal/fabricengine#WireJunctionsWith`
- `internal/fabricengine#regenerateAfterVerb`

**Intent:** Run `Topology.Checkout` as a core flow through `runRule`, with its rollback as the inverse action list of what it switched and created (D2, D3, D4, D6), and move `checkoutstate.go`'s one rule, the paths a checkout state reports, into the core.
Checkout's reads, errors and mutation entries stay as today (D5).

`CheckoutFacts`, the snapshot's new `Checkout` field, holds the handed branch and, per field:
`FieldCheckoutGuards` (`PhasePreLock`): the records worktree's empty-marker stop, its move-record stop, whether a merge blocks a mutation, and whether its tracked files are dirty, each read only once the one before it passed, as today, and each read error kept;
`FieldCheckoutTarget`: the target records branch's anchor against the worktree's, with whether the code checkout tracks the target anchor (today's `refuseTargetAnchorChange` reads, which return the refusal wrapping `ErrAnchorChange` as today);
`FieldCheckoutBranches`: the code branch and the records branch checked out, the latter empty when detached.

`CheckoutRule` refuses in today's order, each with today's error: the empty marker, the move record, `*ErrMergeInProgress`, "weft worktree has uncommitted changes; stash or commit before checkout", and the anchor change.
It then lists `ActionCodeSwitch` (`Ref` the branch); `ActionRecordsSwitch`, whose runner is today's switch, adoption from origin or fork of the records branch and keeps whether it created the branch; `ActionJunctionWire`; and `ActionCorrespondenceRefresh`, whose failure does not undo the switch and returns today's "checkout to %q completed, but refreshing the correspondence index failed …".
A failure of the records switch or the wiring answers the inverse: `ActionCodeSwitch` back to the code branch, `ActionRecordsSwitch` back to the records branch when one was checked out, and `ActionRefDelete` of a records branch the checkout created, whose runner presents it to `destroy.go` and logs a refusal as today; a failed switch back is read past, as today's rollback discards its errors.
`CheckoutVerdict` says the regeneration runs on every exit once the guards passed and the branches were read, as the deferred `regenerateAfterVerb` does today; a failed `FieldCheckoutBranches` read of the code branch returns before it, as today.
`Topology.runCheckout` drives it with `checkoutSteps`, which keeps the error of the first action whose outcome is not done, set once by a wrapper around each runner and never overwritten by an inverse switch's or the regeneration's error;
after the inverse switches, `Checkout` returns that error with today's wrapped text and identity, as today's code returns `err` after `rollbackSwitch` (`checkout.go:109-121`).
`Checkout` keeps its signature and builds today's `CheckoutResult`.
`CheckoutSnapshotForTest`, in `export_test.go`, returns what `runCheckout` returns with the result.

`CheckoutPaths` is `readCheckoutState`'s rule: the changed paths made relative to the root and slash-separated, both lists sorted and never nil; `readCheckoutState` keeps its reads and errors and calls it.

**Tests.**
`TestCheckoutFlow` (tier0, parallel) walks each guard and its refusal in order, the anchor refusal, the switches listed, the records switch failure and the wiring failure each answering the inverse with and without a created records branch and with a detached records worktree, a failed switch back read past, the refresh failure leaving the switch, the regeneration flag, a failed code-branch read with no regeneration, and `CheckoutPaths`' relative and sorted lists.
It adds about 0.05 seconds to a tier0 run.
`TestCheckout_RefusesAnotherAnchor` is the flow's seam test: one case runs through `CheckoutSnapshotForTest` and asserts the fields read on the real pair, the actions run, and the checkout's printed mutation entries as a literal list, written against today's code (D4, D5).
`TestCheckout_RefusesAnotherAnchor`'s empty-marker and move-record subtests stay only for the engine read each alone pins, which the change description names: the empty marker's read of the records worktree's marker file on disk, behind the empty-marker stop, and the move record's read from the records worktree on disk, behind the move-record stop; their refusal order is the flow's rows.
Kept: `TestCheckout_FailureDeletesWeftBranchAdoptedFromOrigin` (the inverse delete through `destroy.go`), which also asserts the records branch it deletes is the one the switch adopted from origin; `TestCheckoutStates` (the reads); and the checkout subtests of `internal/ideengine`'s `TestFabricVerbsRegenerateHubWorkspace`, where card 2 moves them (the regeneration on a checkout's success and rollback exits, and none on a refusal).
Unverified: whether another tier1 test pins the checkout's two guard reads on a real worktree; the anchor, add and move-record tests that write a marker or a move record (`grep -ln writeMoveRecord internal/fabricengine/*_test.go`) were not read for a checkout.

`internal/fabriccore/doc.go` gains: the flow of a checkout, which refuses before switching, switches both sides and re-wires, and on a failure switches both back and deletes a records branch it created.

**ImpactSummary:** `Topology.Checkout` runs as one core flow whose rollback is an inverse action list; its callers in fabriccli see the same results and errors, and `checkoutstate.go`'s path rule moves to the core.

**Commit:** 9: fabric: run checkout as a core flow with its rollback as the inverse action list
