```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points (lens code-scope). The record has no `Added after Discussion` entries.

**Changes, and what each traces to**

1. Dropping Go build-cache entries written while the RAM root was low, and not keeping that run's build (`cachefault.go`, `golangcachefault.go`, `runsession.go`): goal 1.
2. Cache-fault detection, `RunResult.CacheFault`, `EndCacheFault` and the caller's no-verdict handling: goal 2.
3. Free-space floor per active run, a fresh reading per grant, and `shortMB` trims (`rootrules.go`, `scheduler.go`, `trim.go`, `ramroot.go`): goal 3, and partly goal 1.
4. `awaitPeersAhead` and `needsPeer`: goal 4, first two points.
5. Reworded refusals in `farmlisten`, `farmserve/connection.go` and `failPlacement`: goal 4, third point, and the operator rule.
6. Reruns of farm-pinned calls stay on the farm, including `localRerunBar`, `rerunOnPeer` and the unconfirmed budget: the lead ("retried on the farm") and the operator rule.
7. `runEnd.farmFault`, `FarmFaultLine`, the closing precedence, and the detached-fixer and red-first readers: the lead ("never handed to a fixer").
8. `Result.FarmFault`, and the `gateStop`, `judgeBatchGate` and `gateHaltKind` changes: goal 5.
9. `--host local` removed from ways forward, with `timedHostCaveat` and `restoreOnFarm` deleted: the operator rule, plus edits it forces.
10. `awaitRunner` extraction, the move of `runEnd` to `closing.go`, and doc and test edits: forced by the changes above.

No change is untraced.

**Decisions, and what builds each**

| Decision | Built by |
|---|---|
| Lead: infrastructure fault, retried on the farm, no fixer | 2, 6, 7, 8; partial, see finding 1 |
| Operator rule: no fallback to, or way forward naming, `--host local` | 5, 6, 9; partial, see findings 1 and 3 |
| Goal 1: find the cause, keep build inputs whole | 1, 3, and the `Root-Cause` trailer of 97550e23a |
| Goal 2: detect, clear, rerun | 2 |
| Goal 3: check space before placing, reclaim or wait | 3 |
| Goal 4a: check the build before any slot wait or tier | 4; partial, see finding 2 |
| Goal 4b: wait for the release or name the wait | 4, 5, and the existing `ReleaseWait` |
| Goal 4c: refusal text matches the next call | 5 |
| Goal 5: "did not run" told apart, no fixer, wait or halt with the real remedy | 7, 8 |

**Findings**

1. **MEDIUM, scope**, `internal/gatecli/farmroute.go`, end of `runFarm`.
   - Summary: a farm fault is retried on the farm only for a pinned call or a kept-off row; `auto` and `farm-first` calls still rerun on the hub's machine.
   - Evidence: the condition `len(e.keptOff) > 0 || e.farmPinned() && failedRun != ""` sends every other call to `rerunAfterFarm`, "running it once more on this machine". `internal/gatecli/farmdoc.go` still says a no-verdict attempt "is rerun once on local slots".
   - Why it matters: the goal says every such case is "retried on the farm", and issue #529's complaint was the rerun on the hub that "added minutes of slot waits".
   - Limit: under `auto` this machine is a configured candidate, so the handler may read the operator rule more narrowly.

2. **LOW, scope**, `internal/gatecli/farmfault.go:50-53`, `needsPeer`.
   - Summary: a guard step never counts as needing a peer, so a skew that only a guard run meets shows after earlier runs.
   - Evidence: `if run.guardStep … return false`. In a pinned call whose listed tiers are barred to this machine or carried green, those runs go first, and the guard then fails in `placeRun`.
   - Why it matters: goal 4 asks that a skew show "before any slot wait or tier runs". The change description says "a later run" without this exception.

3. **LOW, scope**, `contracts/specs/gate-timed-host-spec.md:17-18` and `docs/typescript-hub.md:117-119`.
   - Summary: two texts the diff leaves alone still give `--host local` as the step to take when the farm cannot serve.
   - Evidence: the spec says that when the farm cannot run one side, "the whole comparison … runs again with `--host local`". The TypeScript guide says `node_modules` comes "from a call with `--host local`, such as a local rerun after a farm attempt".
   - Why it matters: the operator rule says never to name it in a way forward. The plain descriptions of the setting (`docs/python-hub.md:255`, `docs/typescript-hub.md:311`) are not ways forward, so I do not flag them.

Tool calls: none. No throwaway repository created.
