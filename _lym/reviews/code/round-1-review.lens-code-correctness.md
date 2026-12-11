```yaml
lens: code-correctness
outcome: reported
```

Task: review this diff through the code-correctness lens.

**Each function or branch, the case run, and the verdict**

- `weavercli/wiring.go` Commit seam, plan restore and archived record present, `loc.WorktreeName` = "slug". `ResolveRunID(loc, SelfRunID)` gives "slug", never empty. `messageWithTrailers` reads the warp HEAD after `ResetCode` moved it, so `Warp-SHA` is the start SHA. `lastTransitionCommitOn(..., "slug")` finds this commit. **Correct.**
- The same seam when `present` is empty: no commit, so no transition. On a full reset this can't happen, because the archived record and the restored plan are always present. In `resetOverAbsentState` the seam is reached only when records are pending, and the warp is already at the start, so the transition names the start. **Correct.**
- The same seam when `opts.SkipGit` is set: no commit. That matches the old behaviour. **Correct.**
- `driftGateHandedToParent`:
  - Gate error, pass, pending or terminal result: passed through unchanged. **Correct.**
  - Report missing or unparseable: non-terminal, so the attempt is re-prompted. **Correct.**
  - OK report with drift failing: non-terminal. **Correct.**
  - NEEDS_PARENT report with drift failing: terminal, with the need prefixed to the findings. **Correct.**
  - Drift entry configured with `pass_on_cap: true` and a NEEDS_PARENT report: `evaluateGate` returns the gate error "returned a terminal result but is pass_on_cap", Wait fails, and the attempt is recorded lost. **Wrong** (finding 3).
  - The drift entry never carries `Final` or `Forked` (`entries_gate.go:168`), so the closure the wrapper leaves unwrapped is never used. **Correct.**
- `batchGateSpec`:
  - `driftGate` empty: rowGates unchanged. **Correct.**
  - Entry with a nil Gate: not wrapped. **Correct.**
  - Called from `resumeAttempt` via ProbeGated: wrapped with the same report path. **Correct.**
- `classifyAttempt` and `entryFailed`:
  - NEEDS_PARENT with drift terminal-failed: `evaluateGate` sets `line.State = GateEntryFailed` before it sets terminal (`wait.go` evaluateGate), so `DriftGateFailed` is true. **Correct.**
  - NEEDS_PARENT where the batch gate failed: drift is `NotReached`, so the flag is false. **Correct.**
  - Nil gate or empty name: false. **Correct.**
- `endAttempt` on a needs-parent verdict: the flag is copied onto the attempt before the state save. **Correct.**
- `markNeedsParentStop`:
  - Nil attempt: only the count is set. **Correct.**
  - The amendment read fails while the scope already holds N > 0 amendments: `AwaitsDriftAmend` = true, `DriftAmendments` = 0, and the error goes only into the cause text. At the next re-entry, `len(amendments)` = N > 0, so the refusal lets it through with no new amendment, and the digest lists all N as "since the stop". **Wrong** (finding 1).
- The `runBatch` stop closure: `latestAttempt` returns the attempt `settleAttempt` just ended, with `DriftGateFailed` already set. **Correct.**
- `judgeOpenBatch` on a needs-parent last attempt: marked the same way. **Correct.**
- `reenter`:
  - AwaitsDriftAmend with an unchanged count: refused, with the way forward. **Correct.**
  - Read error: returned as an error, so the run is stuck. **Correct.**
  - The refusal path runs after `RestampBaseline`, which writes the stored plan baseline into runDir (`fingerprint.go:265-283`), but `state.json` is not saved. The doc says "The refusal starts nothing". It starts no attempt, but it writes the stored baseline while the state's fingerprint and hashes are not saved with it. **Partly wrong** (finding 2).
- `parentStepDigest`:
  - Stop present, count 2, three amendments now: lists the third only. **Correct.**
  - Count above the number of amendments read: clamped by `min`. **Correct.**
  - Nil stop: since = 0, so every amendment is listed. Only reachable with no saved stop, which no path in my context produces. **Correct in practice.**
  - Read error: `runBatch` returns an error before any attempt is saved, and the next call re-enters again. **Correct.**
- `runBatch` digest switch, prior outcome needs-parent: the outer `err` is reused. **Correct.**
- `weaverDriftAmendments`:
  - Scope not found: nil, nil. **Correct.**
  - Read error: passed up. **Correct.**
  - Empty body: no fence. **Correct.**
- `RunDeps.driftAmendments` with a nil seam: none. **Correct.**

**Findings**

1. **LOW, design.** Location: `internal/weaverengine/run.go`, `markNeedsParentStop`.
   - Summary: a failed amendment read at the stop leaves `DriftAmendments` at 0 while `AwaitsDriftAmend` is true. A later re-entry then passes the refusal on amendments that predate the stop, and the digest labels all of them as recorded since the stop. The failure only shows in the stop's cause text, and the run continues past the stop it should still be blocking on.
   - Evidence: `run.go` markNeedsParentStop (the error is returned after `AwaitsDriftAmend` is set and before the count is set), and `resume.go` reenter `len(amendments) <= stop.DriftAmendments`.
   - Fix: on a failed read, mark the count unknown, for example by keeping the stop refusing until a read succeeds and recording the count then, or by failing the stop save.
2. **LOW, design.** Location: `internal/weaverengine/resume.go`, `reenter`, the needs-parent branch.
   - Summary: the drift-amend refusal is checked after `runplan.RestampBaseline`, which writes the stored plan baseline to runDir, and then returns without saving `state.json`. The refused re-step therefore changes the on-disk baseline but not the state's fingerprint and hashes, contrary to the doc's "The refusal starts nothing".
   - Evidence: `resume.go` reenter (MapPartition, then RestampBaseline, then the refusal), and `runplan/fingerprint.go:265-283` (`StorePlanBaseline(runDir, ...)`).
   - Fix: check the refusal before `MapPartition` and `RestampBaseline`.
3. **LOW, design.** Location: `internal/weaverengine/strand.go`, `batchGateSpec` and `driftGateHandedToParent`.
   - Summary: a hub may set `pass_on_cap: true` on the weaver row's drift entry (`gateEntryKeys`). The wrapper then returns Terminal from a PassOnCap entry, which shuttle treats as a gate error ("returned a terminal result but is pass_on_cap"). A NEEDS_PARENT attempt over a failing drift is then recorded lost and retried instead of stopping for the parent.
   - Evidence: `shedrecipe/entries_gate.go:21` and `:153-168`, and `shuttleengine/wait.go` evaluateGate `if result.Terminal && entry.PassOnCap`.
   - Fix: wrap only when `!entry.PassOnCap`.

Tool calls:
1. Read `entries_gate.go` 60-72 and 140-170, `arras-recipe.yaml` 365-400 and `fingerprint.go` 260-300: the manifest did not cover whether the drift entry carries Final, Forked or PassOnCap, how the shipped Weave row configures it, or what RestampBaseline writes.

I created no throwaway repositories.
