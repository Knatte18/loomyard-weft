```yaml
lens: guard-reach
outcome: reported
```

**Per guard — reachable or not**

- Card 1: `StaleBeamWorkspaces` mark/kept rows — reachable; unreadable candidate left before the rule — reachable (as today).
- Card 2: `SetWorkspaceBuilder(nil)` regeneration writing nothing — reachable via the new subtest; `build workspace of beam <slug>` failure — reachable via the failing-builder subtest; `BuildWorkspaceFile`'s refusal of a `BeamWorkspaceMark` member — not reachable, declared a fail-loud wiring guard (exempt per rubric); `lymWrittenInPrime` with no builder — reachable via `TestHubWork_CountsTheBuildersWrittenPathsAsLyms`.
- Card 3: no guard.
- Card 4: no guard (pure rules over reachable inputs).
- Card 5: `JudgeJunction`/`JudgeJunctionRemoval` stops — reachable (today's states); `JudgeScratchLink` failed-exclude leave and the other leaves — reachable; `UnwireVerdict` rows — reachable.
- Card 6: ambiguous other-prefix candidates — reachable; no-origin-remote answering none — reachable.
- Card 7: `RefuseAddParent` first call with only entry facts — the later refusals are reachable on zero-valued facts (finding 4); `FindAdoptCheckedOut` — reachable; `NewPairAnchor` — reachable.
- Card 8: unsupplied run-records seam refusal before the teardown lock — reachable (`SetRunRecordPaths(nil)`); rollback through `addFailAfterWarpHook` — NOT reachable (finding 1); `AddVerdict` returning "the original failure's error" after rollback and regeneration — NOT reachable via `keepingLastError` (finding 2); inverse of a failed code-worktree add — reachable but a branch today's code does not take (finding 3); other stops in `AddRule`'s order — reachable.
- Card 9: guards and anchor refusal — reachable; inverse on records-switch/wiring failure — reachable; "actions run" in seam test — not reachable on the named test's cases (finding 5).
- Card 10: `ExistingHubRefusal` rows, shortname, anchor rows — reachable.
- Card 11: argument/layout/hub/probe/subpath refusals — reachable; teardown after hub creation and after failed prime resolve — reachable; `checkResetTarget` refusal in the one-argument form — today's code never reaches it there (finding 6).
- Card 12: pull's seam refusal — reachable (`PullRule` asks `FieldSeams` first); reconcile's regeneration — reachable once `runReconcile` returns no error (`reconcile.go:41-44`).

**Findings**

1. **BLOCKING · consistency · `_lym/plan/08-add-flow.md` ("Actions", `addFailAfterWarpHook` line)** — The card fires `addFailAfterWarpHook` "at the start of the runner after the code worktree's add", i.e. `ActionHookInstall`'s runner, while the same card says an `ActionHookInstall` failure "is logged and never read" and `TestAddFlow` has rows where "the hook failures [are] read past". The hook's injected error is therefore read past and `AddRollback` is never answered through it; `TestVerbsRegenerateHubWorkspace/AddFailedByTheHookStillRegenerates` expects `Add` to return the injected error and would fail. Evidence: `internal/fabricengine/verbs_regenerate_integration_test.go:41-45`, `internal/fabricengine/add.go:575-587`.
2. **BLOCKING · design · `_lym/plan/08-add-flow.md` ("Rollback": "`AddVerdict` returns the stop or the original failure's error"; `Topology.runAdd` "wrapped by `keepingLastError`")** — `keepingLastError` stores only the last-run action's error; after a failure the rule runs inverse actions and then `ActionWorkspaceRegenerate` (whose runner never fails), so `last` ends nil or an inverse's error, and `runRule` returns nil on an empty answer. `Outcome` carries only `Detail` text, so the core cannot rebuild today's wrapped/typed errors (`ErrStrayPathKept`, "commit parent branch record: %w"). Same holds for card 9's `CheckoutVerdict`/card 11's `CloneVerdict` after an inverse runs. Evidence: `internal/fabricengine/executor.go:27-35,173-174`, `internal/fabriccore/action.go:157-162`, `internal/fabricengine/merge.go:135-139`.
3. **BLOCKING · decision · `_lym/plan/08-add-flow.md` ("Once an action from the code worktree's add on fails, the rule answers AddRollback … the failed one included") with the overview's rollback rule** — Today a failed `createGitWorktree` returns without rollback (`add.go:562-564`) and hands back zero tokens on failure (`destroy.go:2025-2027`). The card's inverse list would still run junction unwire, `ActionWorktreeRemove` and `ActionRefDelete` with zero tokens, and `git worktree prune`; `destroy.go` refuses the deletes and the branch-delete refusal logs a warning today's code never prints — a D5 departure.
4. **MEDIUM · consistency · `_lym/plan/07-add-preflight-rules.md` (two-call `RefuseAddParent`)** — The first call sets only the entry facts, so HEAD facts are zero (not detached, branch ""); with `""` neither a pair name nor carrying a records branch, `RefuseAddParent` would refuse a forkable parent with the "not its own pair branch" text before HEAD is read. `AddParentFacts` names no "HEAD read" flag. Evidence: `internal/fabricengine/addparent.go:34-75`.
5. **MEDIUM · consistency · `_lym/plan/09-checkout-flow.md` (seam test)** — `TestCheckout_RefusesAnotherAnchor` is named the flow's seam test asserting "the actions run, and the checkout's printed mutation entries as a literal list", but every case read refuses at the anchor guard before any action, so no case reaches an action or a mutation entry. Evidence: `internal/fabricengine/checkout_anchor_integration_test.go:72-126`, `checkout.go:68-70`.
6. **LOW · consistency · `_lym/plan/11-clone-flow.md` (`FieldCloneHub` "under --reset, checkResetTarget's answer")** — Today the one-argument form calls `checkResetTarget` nowhere (its hub check falls to `resetHub`/the later stat); a `FieldCloneHub` that reads it in every form adds a reset-target refusal today's code never reaches there. Evidence: `internal/fabricengine/clone.go:474-500,520-526`.

Tool calls:
- Read `addparent.go` — the context lacked `resolveAddParent`'s read/refusal order for card 7.
- Read `reconcile.go` and `TestCheckout_RefusesAnotherAnchor` cases — the context lacked reconcile's regeneration reach (card 12) and the seam test's cases (card 9).
- Read `seedLymJunction`'s branches — the context lacked junction.go for card 5's stop order.
