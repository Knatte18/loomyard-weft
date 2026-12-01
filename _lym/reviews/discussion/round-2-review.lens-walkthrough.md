```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision run end to end on one concrete case, checked against its stated purpose.

**Decisions walked**
- D1 (pull's fast-forward cap of 10): case is a records-side fast-forward followed by a code-side fast-forward. **Purpose not met.** The listed processes do not match what the mechanism runs (finding W1).
- D1 and the open risk (line targets): case is the record's own estimates plugged into its arithmetic. **Purpose not met.** The targets are not shown reachable (finding W2).
- D2 (one snapshot reader, status once per side and phase): case is pull's code side, from the `WarpDirty` read to the `ResetHard` action through the gate. **Broken.** The gate runs a second `git status` in the same phase (part of W1).
- D2 (in-process remote URL): case is reconcile's warp binding when global config sets `url.<base>.insteadOf`. **Behaviour changes, and the record says nothing about it** (finding W4).
- D3 (token store and inverse action): case is an add rolled back after a worktree creation. **Held.** The token is keyed by the creation, and the inverse names it for the gate in `destroy.go`.
- D3 and D4 (hard reset reached only from `destroy.go`): case is pull's `ActionResetHard` runner. **Held**, since the runner lives in `destroy.go` and runs `checkPathRequest`.
- D4 (ahead and behind as one `rev-list --left-right --count`): case is pull's `FieldWarpFastForward` and `ReachableAnchor` ancestry. **Held**, pinned by the recorded run on git 2.53.0.
- D5 (rules into the core): case is `originTargets` becoming a core row over read facts. **Held** at record level.
- D6 (comment cut): figures checked, 7,714 comment lines and a 757-line `doc.go`. **Held.**
- D7 (remote-refs lock interleaving): case is a test that holds `gitrepo` `HoldRemoteRefs`, then starts a pull. **Mechanism unclear** (finding W3).
- D7 (records write lock and pair push lock): case is the engine-held lock with `lockWaitHook` fired before the wait. **Held.**
- D8, D9 and D10: case is a message-text assertion outside fabric becoming an `errors.Is` check. **Held.**

**Findings**

W1 — MEDIUM, design, `_lym/discussion/decision-record.md:45-48` (D1's pull list), against D2's status bullet at `:76`
- Summary: the fast-forward process list includes a reanchor commit the fast-forward path never runs, and leaves out the gate's own `git status` before the code-side reset. That second status also breaks D2's "one `git status` per side and phase".
- Walk of the code side: fetch (`FieldWarpFetch`), owed-tips count (`FieldWarpOwed`), status (`FieldWarpDirty`), ahead and behind count (`FieldWarpFastForward`). The fast-forward branch then returns only the `ActionResetHard` action (`internal/fabriccore/pull.go:356-360`). The reanchor commit is emitted only on the rewrite path after the index is rebuilt (`pull.go:397`).
- The reset runs `resetHardTo` → `checkPathRequest` → `checkPathDirtiness` → `worktreeDirty`, which spawns `git status --porcelain` (`internal/fabricengine/destroy.go:2187-2189`, `:912`, `:938`; `internal/fabricengine/dirtiness.go:45-54`). D3 keeps that live check "as today".
- Fix:
  - Rebuild the list from the core rule's fast-forward path: drop the reanchor commit and count the gate's status probe.
  - Restate the cap if the count moves.
  - Have D2's status bullet say whether the destruction gate's live probe counts as the phase's status read or as an extra spawn PATTERN-fabric-core requires.

W2 — BLOCKING, design, `_lym/discussion/decision-record.md:265-269` (open risk), against D1's table at `:32-33`
- Summary: run through the record's own estimates, neither line target is met, and finding the missing cuts is left to the plan. The entry asked for "reachable targets" set before the run.
- Walk: the engine estimates cut 14.5k to 16.5k lines from 34,584, so the engine lands at 18,084 to 20,084, above the 17,500 target.
- Adding the other fabric packages (20,101), the core's growth (0.6k) and the client packages' growth (1k to 1.5k) puts fabric at about 39.8k to 42.7k. That is above 40,000 for all but the most favourable estimates, and in the worst case above the entry's own 40,442.
- Evidence: the decision record's lines 265-268, 303 and 309, and the measured 34,584 engine and 20,101 other-fabric lines at `0e4f21e36`.
- This is a deferred research question under the rubric.
- Fix: research and name the source of the missing 0.6k to 2.6k engine lines, or set both targets to what the estimates reach and state the result against the board's 40,442.

W3 — LOW, design, `_lym/discussion/decision-record.md:184-185` (D7's lock bullet)
- Summary: the hook "extended to `internal/gitrepo`'s remote-refs lock" has no stated place to fire, and the record does not name the verb the test drives.
- Evidence: `lockWaitHook` lives in `internal/fabricengine/merge.go:30-40` and fires only where the engine takes a lock. `gitrepo` takes the remote-refs lock inside `withRemoteRefs`, for example `Pull` at `internal/gitrepo/pull.go:38`. `gitrepo` cannot call an engine hook, and a `gitrepo` hook set from the engine's tests would need an exported production setter that only tests call, against PATTERN-test-only-code.
- Walk: the mechanism works only if the engine fires the hook with the lock's path before it calls a `gitrepo` method that takes the lock. The record does not say that.
- Fix: state that the engine fires the hook with the remote-refs lock path before such a call, and name the verb, for example pull's records fetch.

W4 — LOW, design, `_lym/discussion/decision-record.md:47-48` and `:67-69` (D1's pull paragraph and D2's config bullet)
- Summary: "remote URL reads run in-process" changes `reconcileWarpBinding`'s value whenever global config sets `url.<base>.insteadOf`, and no tool fact is pinned for it.
- Evidence: `reconcileWarpBinding` runs `git remote get-url origin` (`internal/fabricengine/reconcile.go:254`), which applies `insteadOf`. The in-process `gitrepo` `RemoteURL` returns the raw `urls[0]` from the repository's own config (`internal/gitrepo/remote.go:47-61`).
- Fix: keep this read a git read, or state and pin that the binding comparison takes the unrewritten URL.

**Tool calls**
1. grep for `PullWeft`'s git calls: my context lacked what the records-side runner spawns.
2. `recordsgit.go:240-275` and `gitrepo` `Pull`: to see that `pull --ff-only` runs under the remote-refs lock inside `gitrepo`, which my context lacked.

I created no throwaway repositories.
