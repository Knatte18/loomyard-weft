```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case.

**Findings**

1. **BLOCKING — D2 (read each field once).** A field read before the lock is never read again under the lock.
   - Case: a verb whose rule asks a field, such as dirtiness or a branch tip, in its pre-lock phase for an early refusal, then asks the same field again in the under-lock phase.
   - Today `runRule` calls `read(latest, answer.Read, &snapshot)` for every phase request (`executor.go` ~153), so the under-lock read is fresh.
   - Under D2 the reader serves the cached pre-lock value, because only `Reread` forces a fresh read. That value can be changed by another process between the two phases.
   - So the under-lock check judges stale state. This defeats PATTERN-fabric-core's phase rule ("under the verb's lock"), which D2 claims to keep.
   - Fix: scope the cache to a phase. A field asked in a later phase is read again, or the cache is cleared when a lock is taken.

2. **MEDIUM — D3 (a runner's result reaches the rule only as its outcome).** Runner data has nowhere to go.
   - `fabriccore.Outcome` carries only `Action`, `Class` and `Detail`, the error string (`executor.go` 175-178).
   - Runners today write their results into steps structs. Examples: `s.facts.WarpHead`, which `recordWarpAdvance(s.rec, s.facts.WarpHead)` reads (`pull.go` ~660); the ownership token a rollback must present (PATTERN-fabric-core); and the values a public verb returns to its caller (D9).
   - With the steps structs gone, those values cannot reach the next rule, the inverse action or the verb's result.
   - Fix: D3 must say where they go, for example an outcome payload in core fields or engine-side storage per run.

3. **MEDIUM — D1/D2 (pull's fast-forward case at most 8).** The derivation leaves out steps pull runs today.
   - The record counts fetch, ahead/behind and status per side, plus one fast-forward of the warp.
   - Today's pull also runs:
     - `primeAheadByOwedTips`, two `rev-list --count` (`pull.go` 387 and 878);
     - the reanchor commit (`ActionReanchorCommit`, `pull.go` 596 and 666);
     - the weft fast-forward (`PullWeft`);
     - `RemoteFetchRefspecs` with each fetch.
   - Walked through, that is 10 or more processes, not 8, unless D8 removes the reanchor commit or the owed-tips counts. The record says neither.
   - Fix: re-derive the 8, or name which steps are dropped.

4. **MEDIUM — Notes / D7 / D1 (write the broad tests first).** That order fails a gate on the first card.
   - The builder call total is 2,001 against a cap of 2,001, exactly full.
   - Adding D7's broad tests at the merge base, before old tests go, fails `TestEngineTests_StayWithinTheBuilderCallCap`.
   - Fix: the sequencing must remove old tests or raise the cap in the same card.

5. **MEDIUM — D4 (no engine file calls `gitexec`).** Destructive git commands would leave the chokepoint.
   - `destroy.go`'s primitives (`branch -D`, `worktree remove`/`repair`, origin deletes) and `housekeeping.go`'s gc would become `internal/gitrepo` methods.
   - Any package could then call those destructive methods, so `destroy.go` stops being the only place that holds them, which PATTERN-fabric-boundary requires.
   - D4 is silent on this.
   - Fix: carve out `destroy.go` and `housekeeping.go`, or state the bound.

6. **LOW — D4 (`gitrepo.New` only in the reader and the runner registry).** Two call sites mean two opens per side unless they share one handle. The stated purpose, one open per run per side, needs the handle passed from the reader to the registry.

7. **LOW — D2 (second fetch only after a rejected push).** Core loops that wait and then read origin again would fetch once at most. An example is a backoff wait in a reconcile or landing judge whose stale field is a tracking ref. The record does not check whether such loops exist today.

8. **LOW — D10 / PATTERN changes.** The new PATTERN-fabric-core line drops "seams speak fabric's vocabulary". D10 also says the line takes D7 ("broad flow tests only"), but the prescribed text says nothing about tests.

**Decisions walked**

| Decision | Case used | Purpose met? |
|---|---|---|
| D1 | pull figure, cap sequencing | No (findings 3, 4) |
| D2 | pre-lock then under-lock read of one field | No (finding 1) |
| D3 | pull's `recordWarpAdvance` and the rollback token | No (finding 2) |
| D4 | a `destroy.go` branch delete moved into `gitrepo` | Weakened (finding 5); handle (finding 6) |
| D5 | seed-push outcome with the error class as a fact | Met |
| D6 | `doc.go` cut | Met |
| D7 | broad tests added at the merge base | Ordering broken (finding 4); otherwise met |
| D8 | message wording changes while sentinels stay | Met |
| D9 | broad tests drive the old engine unchanged | Met |
| D10 | the line text against D10's own claims | Partial (finding 8) |

**Tool calls**
- grep of `executor.go` and `pull.go` for `Reread`, reanchor and owed tips: my context lacked the executor's reread behaviour and pull's remaining steps.
- Read of `executor.go` lines 150-194: to confirm phase reads, outcome shape and reread handling, which the explorer summary left ambiguous.
