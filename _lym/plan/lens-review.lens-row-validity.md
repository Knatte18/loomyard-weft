```yaml
lens: row-validity
outcome: reported
```

Row-validity review of the 17-card plan for the tented host runs.

**BLOCKING**
1. **Card 11 (tent-code-store-env): adding `LYM_WORKTREE` breaks exact-line tests the card does not list.** `tentConfinement` is the confinement for every tented start, revival and code run (`internal/shuttleengine/tenter.go:145`, `:485`, `:608`). Once it adds `LYM_WORKTREE`, every rendered line gains the variable. These assertions pin the current line exactly:
   - `TestRunner_StartsSessionsInTenter` (`internal/shuttleengine/tenter_test.go:65-66`)
   - the expected-line builders at `tenter_test.go:114` and `:118`, which `TestLaunchInTenter`, `TestRevivalLine` or `TestCodeRunConfinement` use (`tenter_test.go:22`, `:379`, `:444`)

   The card lists only `TestTentAccount`, so its own tier0 gate fails. Fix: add those test members under `**Edit:**` and update their expected lines.

**MEDIUM**
2. **Card 7: the stage-directory row cannot be reached.** The row says the stage directory held the copy and git's lock while the stage ran, "asserted by a wrapper that lists it". But `OpenHostGit(l)` always builds its confined handle from `tenting.Look()` and `ForHostGit`, and offers no seam for a test wrapper. No listed helper lets the test swap the wrap. Either add a seam (a field with a stated nil meaning) or assert it another way, such as a tenter stand-in on PATH that logs its `--set stage_dir=` value.
3. **Card 8: the test needs chained origin records that no listed helper builds.** `TestHostMerge_StepsActOnTheOwnBranchOnly` needs a beam and a merge-task pair whose origin records chain to a parent branch. `addBroadPair(t, h, slug)` (`internal/fabricengine/broadrig_test.go:115`) takes no parent and writes no origin parent. The helper or fixture step is missing from the card, and without it `HostMergeIn` takes its "origin names no parent" refusal, not the merge rows.
4. **Card 17: no listed helper can make the merge-task writer's strand.** `addPairStrand` (`internal/creelcli/smoke_broker_test.go:206`) adds a strand to the rig's template pair (`h.pairReed`). That slug is no merge-task slug, so `IsMergeTaskWriter` (`darnengine.IsMergeTaskSlug`, `internal/darnengine/mergetask.go:19`) refuses it. The test needs a strand in the new `<beam>-merge-in` pair's reed session, and the Master strand of the pair that holds the seeded webster state. Neither helper is listed, so as written every `fabric-merge` row reaches the `gated-caller` refusal rather than the host merge.
5. **Card 12: the test runs a path its named fixture does not drive.** `TestResetForTent_MovesOnlyTheOwnBranch` names `newResetFixture` (`internal/webstercli/reset_test.go:48`). `ResetForTent` wires its own CLI the way `RunAndSync` does, so the fixture's hand-built `cli` is never used. The fixture also has no origin remote holding the pair branch, and no recorded batch report or batch state with a report-head. The helpers that seed the report, the state and origin's branch are not listed.
6. **Card 12: the "before taking the state lock" row is not observable.** The row asserts that a tented `--to start` refuses before `AcquireStateMutation`. The card names no way to observe that, such as holding the lock in the test and requiring a refusal with no wait. The row as described fails nowhere if the order is wrong.

**LOW**
7. **Card 14: should be rows, not a new test.** `TestTentedCodeStoreGuard` drives the same fabric root pre-run guard, the same parent harness and the same `t.Setenv` strand name as `TestSandboxedRoleGuard` (`internal/fabriccli/roleguard_test.go`). Its rows belong there as subtests (rubric "Test economy").
8. **Card 4: should be a step, not a new test.** `TestMergePrimitives` (`internal/gitrepo/merge_integration_test.go:513`) already calls `MergeTree`. The tent case could be a step there. The `t.Setenv` alone does not justify a new top-level test if that test is serial.
9. **Card 2: the wrapper's own variables are never asserted.** `RunWrapped` starts the program with `childEnv(extraEnv)` plus the variables `Wrap` returns as its third result. The row checks only a marker passed in the wrapper's argument list. Dropping the third result, which carries `TENTER_CONFIG_DIR`, would pass card 2's test and only fail at card 7's tier1. Add an assertion on that variable.
10. **Card 7: the `ResetMoving` success row leaves its floor argument unstated.** The pair from `addBroadPair` is pushed, so origin's tip is the own tip. With any floor supplied, a rewind to an ancestor is refused for not containing origin's tip (card 6's rule), so the "moves the branch" row only passes with `floor == ""`. State that, so the row does not pass by accident or fail for the wrong reason.
11. **Card 13: the `webster-reset` row's refusal is not pinned.** It expects "the reset's refusal of a pair with no webster run". `ResetForTent` first runs `HostHeadOnOwn`, then loads state. What the row asserts depends on `PlanReset`'s "the run has no state.json" text, which the card does not pin. Name the asserted text.

Further tool calls:
- grep for the named tests and helpers (`TestPairBranchFlow`, `TestTentAccount`, `fakeBroker`, `newResetFixture`, the `brokerHub` helpers, `ptykit`): to confirm they exist and where.
- read `webstercli/reset_test.go`, `loomcli/brokerrun_integration_test.go`, `fakeBroker` and `TestTentAccount`'s rows: to check the fixtures' shapes against the planned rows.
- read `addPairStrand`, `IsMergeTaskSlug`, tenter's `Check*` exports and the `addBroadPair` signature: to check the e2e and merge fixtures can reach their branches.
- grep `shuttleengine/tenter_test.go` for exact rendered lines: to check what card 11's environment change breaks.
