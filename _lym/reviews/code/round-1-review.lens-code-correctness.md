```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff, which changes only test code and one test-only export.

**List: each function or branch, the case I ran, the result**

`anchor_test.go`, the fake:
- `Worktree` with slug `nobody`: returns a non-nil location with `held` false, and `changeAnchor` stops on `!held`. Correct.
- `UpstreamAnchor` with `upstream` "": `found` is false, so the foreign-owner refusal stands. With "sub", `found` is true. Correct.
- `fakeChange.Apply` with `applyErr` set: `recordFound` stays true, so `fail` takes the standing branch. Correct.
- `fakeChange.Finish`, nil and error: nil clears the record, an error keeps it and reaches `fail`. Correct.
- `fakeChange.Close`: no longer clears a fresh record that was never applied. No kept case fails between `Begin` and `Apply`. Correct for the kept cases.
- `PassInFlight` and `ViewActions` with `passPolls` 2 and `viewPolls` 1: **not correct**, see finding 1.

`TestChangeAnchor`:
- The 13 refusal rows, each traced through `refuseAnchorChange`: each reaches its own refusal, the wanted text appears in that message, and `calls` stays empty. Correct.
- The foreign-run row (upstream "sub", `upstreamOpen`): passes the owner check and stops at the upstream run read. Correct.
- The two admission rows: the first passes through the matching upstream anchor with `runOpen` ignored, the second through the standing record. Correct.
- The prime's move: the wanted call list matches `moveAnchor`'s order. The list is right, but it does not prove the pass wait (finding 1).
- `ApplyFails` and `FinishFails` on `beam1`: the cause is wrapped with `%w`, no dobby starts and the lock is released. Correct.

`remove_test.go`, `TestRemover`:
- Active entry: the ordinary request. Correct.
- Owned elsewhere: the local request. Correct.
- Gone worktree with `ownedElsewhere`: the local request. If the code reconciled instead, the empty report would give the ordinary request and the row would fail. Correct.
- Failed reconcile: `seen` and `wantRequest` are both nil `*Request`, so `DeepEqual` holds. Correct.
- Gone, then busy Bolt, then diverged records: the first two are skipped and the third refuses. Correct.
- `settle` left nil: reached only on `ErrPairNotFound`, which the fake teardown never returns. Correct.
- The combined `wantErr` condition, with an empty and a set value: correct.

`roleguard_test.go`:
- The merged `tt.refused && code != 1` check, for a refused and a passing row: same result as the old `continue` form. Correct.
- The table without `reason`: every row's fields still line up. Correct.

`export_test.go`: `HibernateDaemonLiveForTest` is removed and its only caller went with it. Correct.

**Findings**

1. **MEDIUM, `design`, `internal/fabriccli/anchor_test.go:264`** (the subtest "A move waits out passes and view actions and takes the parent lock before it ends a dobby"): the test passes even when the move ignores passes in flight.
   - **Trace:** `ViewActions` reports an action while `polls < passPolls+viewPolls`, which is 3 readings. `PassInFlight` reports a pass while `polls < passPolls`, the first 2 of those same readings. If `moveAnchor` dropped the pass check, or its `len(busy) == 0` condition, the view action alone would still give three "wait" calls and the same call list.
   - **What was lost:** the old test told the two apart by the logged `note waiting for a pass…` lines. The new fake's `Note` discards them.
   - **Why it matters:** `summary.md` keeps this case because ending a dobby during a pass cuts a write short. No other test I read drives the verb's wait for a pass: `TestInProcessPassOf` and `TestLiveUnsparedChild` test only the readers, and `TestCommand_Anchor` waits only for view actions.
   - **Fix:** let the two waits not overlap, for example by having `ViewActions` report only while `polls >= passPolls && polls < passPolls+viewPolls`. The wanted list stays the same, and dropping either wait then shortens it.
   - **Evidence:** `anchor_test.go:141-157` (the fake) and `264-283` (the subtest); `anchor.go:453-476` (the wait loop).

I ran no tests; these results come from tracing the code.

**Tool calls**
- `anchor_test.go` lines 36-178: the diff context left out the unchanged fake bodies of `ViewActions`, `Sleep` and `LocalBeams`, which decide the wait count.
