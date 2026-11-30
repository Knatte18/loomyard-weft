```yaml
lens: coverage
outcome: reported
```

Coverage lens on the add/clone/workspace plan, run against the decision record and the cards' Intents. I made 2 extra tool calls.

**BLOCKING**

1. **Card 8, D13: the new seam-refusal row fails as written.**
   - The row in `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` asserts that a refused `Add` makes "no worktree, branch or mutation entry".
   - Card 8 runs `validateWorktreeSlug` and then `lockPairTeardown` before the flow, and only then `RefuseUnsupplied`.
   - `lockPairTeardown` appends `KindFileWritten` when it creates the lock file (`internal/fabricengine/teardownlock.go:166`). On a fresh pair the refused add therefore records a mutation, and the row's assertion fails.
   - D13 says a verb "refuses before acting", so the seam refusal also belongs ahead of the teardown lock.

**MEDIUM**

2. **Card 8, D2: the add reads more than it does today before refusing.**
   - `FieldAddTarget` reads the task path, the `git remote` list, the records repository, the records worktree reuse, the adopt answer, the acting HEAD and the default branch in one phase. `AddRule` then refuses in today's order.
   - Today `ErrBranchExists` (`add.go:381`) and `ErrTaskPathTaken` (`add.go:390`) return before `git remote` (`add.go:395`), the HEAD reads (`add.go:451`) and `warpDefaultBranch` (`add.go:464`). An early refusal would now start extra git processes, which D2 forbids ("no verb starts more git processes on any path than its current reads").
   - No `TestAddFlow` row checks that a refused add stops reading at its refusal.

3. **Card 8, D4 and the rollback criterion: one case of a deleted test has no row.**
   - The deleted `TestAddRollback_LiveWeftFromOrigin` pinned that a rollback deletes a local records branch the add created from origin.
   - `TestAddRollback`'s listed rows cover a records branch that existed before the add, a fast-forwarded one, and a code branch taken from origin. None covers a records branch taken from origin and deleted, so the deleted assertion has no successor, contrary to D5.

4. **Card 8, two failure exits before the code worktree have no row.**
   - A failed `ActionBranchFetch` and a refused `ActionStrayPathRemove` both end the add before the code worktree is made, so no rollback runs, but the regeneration still does.
   - `TestAddFlow` lists only "a tracking drop failure ending before anything is made". No row reaches these two exits or their error and regeneration answers.

5. **Card 2, D13 ("a builder that fails is a regeneration failure"): the failure exit is untested.**
   - The build-failure exits, `build workspace: %w` and `build workspace of beam %s: %w` with nothing written, have no row.
   - The echo builder never fails, and the deleted `RefusesAHookMemberOfABeamFileAndWritesNoFile` was the only test of "a refused build writes no file".

6. **Card 2: `lymWrittenInPrime`'s new branches are untested.**
   - Both branches are new: with a builder, the paths come from `Written`; with no builder, none are listed and the editor files count as work.
   - No row in a fabric or ideengine test covers either branch, and nothing asserts `ideengine.Workspace.Written`.

7. **Card 4: the write branch of `ExcludeAnchoredDir` loses its only engine test.**
   - Deleting `TestExcludeAnchoredDir_AnchorsToSubpath` leaves `TestExcludeAnchoredDir_AlreadyIgnoredWritesNothing`, which reaches only the no-write branch.
   - The `AnchoredDirExclude` core row checks the strings. No test shows that `ExcludeAnchoredDir` writes them when `check-ignore` exits 1 (`gitexclude.go:103-123`).

8. **Moved-verb mutation criterion (D4, D5): two moved effects have no literal mutation-list test.**
   - The regeneration (cards 1 and 2) has none. Card 2 changes its entries: no builder writes nothing, and the echo builder writes different bytes.
   - The junction and scratch wiring (card 5, `WireJunctionsWith`) has none either.

9. **Goal fidelity ("Delivers: the rules of … shortnamecommit, weftwiring, … addadoptonly, pairparts … in internal/fabriccore"): some delivered rules have no card.**
   - `CommitShortname`: no card carries it.
   - `weftwiring.go`: `createWeftWorktree`, `removeWeftWorktree` and the `removeJunctionRecords` loop.
   - `addadoptonly.go`: `reusableRecordsWorktree`'s reuse rule.
   - `pairparts.go`: `PairParts`.
   - None of these is moved or named as staying, and the decision record has no added entry dropping them.

**LOW**

10. **Scope (`internal/heddleengine`, `internal/hubreconcile`, `internal/shedrun` listed as changed): no card changes these three packages.**
    - Card 3 rewrites the D12 tests in place and moves the seam subtests to `internal/fabriccli`.
    - That may be correct, but no card explains the departure from the scope list.

11. **Card 9: one exit of the regeneration flag has no row.**
    - Today, a failed `readBranch` of the code checkout returns before the deferred regeneration (`checkout.go:73-87`).
    - Card 9 says the regeneration runs "once the guards passed", and no row reaches a failed `FieldCheckoutBranches` read with no regeneration.

12. **Card 11: two of today's refusals are not named among the rows.**
    - The "could not derive repo name" refusals (`clone.go:423`, `:461`, `:495`) are not named among `TestCloneFlow`'s argument and hub refusal rows.

13. **Card 6: the no-origin-remote branches have no row.**
    - `firstOnOrigin`'s and `originOtherPrefixBranch`'s "no origin remote, ask nothing" exits (`pairbranch.go:561`, `:568`, `:606`) have no `TestPairBranchFlow` row.

**Tool calls**
- I grepped `lockPairTeardown`'s body for `rec.Append`, to tell whether a refusal after the lock records a mutation. My context held only its call site in `add.go`.
- I grepped `internal/hubforge` for `.vscode`, `settings.json` and `tasks.json`, to tell whether the change to `lymWrittenInPrime` breaks the reset tests on hubforge hubs. It found nothing, so they don't break, and finding 6 stays a coverage gap only.
