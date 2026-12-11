```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff changes by hand.

**Functions and branches checked**
1. `Finalize.gateAndFix` narrowing (`internal/landingshed/finalize.go:1216`): correct for every case I ran.
   - Key of scope all, trusted change, `mergeInBase` "base-1": `overDiff` is true and the call is `echo finalize --diff`.
   - `keyRunsWhole` lookup fails, or the scope is diff: false, so the call runs whole.
   - `mergeInBase` empty, as in a resume past the merge: `changeTrustsNarrowing` returns false, so the call runs whole.
2. `overDiff` now stays set on `fz.gate` across a pass: correct.
   - A failed gate leads to `runFixer`, which copies `fz.gate` with `overDiff` set into `newFixerRun` and verifies with the narrowed call.
   - `runFixer` frees the lock, so the outer loop returns at `fz.lockFreed` (finalize.go:684) and the next call reruns `mergeParent` and `gateAndFix`.
   - That pass decides the narrowing again. A fixer change that touches an untrusted file gets `overDiff=false`, a different command string and a whole run. No untrusted change lands on the narrowed pass alone.
3. Pre-verify: `gateAndFix` runs unlocked with `mergeInBase` from the unlocked merge. The locked pass's `mergeParent` resets `mergeInBase` before its own `gateAndFix`. When `checkGate` relies on the narrowed pre-verify pass, the head is the same and so is the narrowing decision. Correct.
4. A stale `mergeInBase` from an earlier merge in the same process: the diff from an older base to the head is a superset of the current one, so the trust check only gets more cautious. Correct.
5. `--diff` base after the merge-in: `parentMergeBase` takes the merge base of HEAD with `origin.ParentBranch` (`internal/gatecli/scope.go:930-947`). After the merge-in that is the merged parent tip, so the diff is the task's whole change. Correct for what the change description claims.
6. Batch chain gate (`finalize_batch.go:657`): it builds its own `newBatchGate`, so `fz.gate.overDiff` does not leak into it. Correct.
7. `verifyGate.gateCall` with `overDiff` false: the command comes back unchanged. Correct.
8. `newBudgetPolicy` droppable flag:
   - `adopt` with no `--diff` sets droppable, and `finalize --diff` does not. Correct.
   - The `copies` and `checkoutRoot` path is unchanged: `off` still wins.
9. `hubUpkeepCalls` (`internal/beamcli/dobbyprime.go:167-193`):
   - No tiers and the none scoper: no keys, so it returns an empty slice and nil. Correct.
   - Go extras and no tiers: upkeep only. Tiers and the go scoper: upkeep, then adopt. Correct.
   - Tiers and the go scoper, with `AgentGateCall("adopt")` refused (for example, the hub's adopt key names a tier the hub does not declare): the function returns nil and the error. Wrong result: see finding 1.
10. `daemon.upkeepCalls` (`internal/dobbyengine/tidy.go`):
    - nil seam: returns nil.
    - Error: logs a warning and returns nil.
    - Empty slice: the prompt takes the no-upkeep fragment, because `len(calls) == 0`.
    - All three are correct.
11. `tidyUpkeepStep`: two calls give two `   - ` items joined by a newline, and the stencil's newline after the marker ends the list. The test expects the trailing newline, which matches. Correct.
12. `computeScope` `request.all` branch: `narrowDiffOnlyTiers(allScope(...))` behaves as before for every request, since the tier0-base branch could no longer be reached. Correct.
13. `TestFinalize_NarrowsTheGateToTheDiff`: the "a failed narrowed gate" row wants `narrowed,narrowed`, which matches item 2. The unreadable-config row has an empty scope, so `keyRunsWhole` is false and it wants `own`. Correct.

**Findings**

1. **LOW · design · `internal/beamcli/dobbyprime.go:183-189`.** If the adopt call fails to render, the upkeep call is dropped too. `hubUpkeepCalls` returns nil and the error on any key's error, so a refused adopt render on a Go hub costs the board tidy its marked upkeep tests as well. `daemon.upkeepCalls` then logs one warning and the tidy runs no upkeep checks at all (`internal/dobbyengine/tidy.go`, `upkeepCalls`). Before the diff, the upkeep call depended on the upkeep key alone. Fix: skip and log a key that fails to render and keep the calls that do render, or render each key on its own.

No other correctness defect found.

Tool calls:
- grep for `request.diff` and the merge-base helpers in gatecli: to learn which base `--diff` uses after the merge-in, which my context did not hold.
- Read `parentMergeBase` and its callers (`internal/gatecli/scope.go:920-960`): same reason.
- grep for the callers of `mergeAndGate`/`gateAndFix` and the outer loop around `finalize.go:681`: to confirm a fixer pass leads to a fresh gate pass rather than a landing.
- Read `AgentGateCall` (`internal/gateslot/tiers.go:561`): to check how it fails on a key the config cannot run.

I created no throwaway repositories.
