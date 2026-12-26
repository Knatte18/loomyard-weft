```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the goal points of the board entry (lens code-scope). The record has no `Added after Discussion` entries and no `## Rulings`.

**Decisions**
- G1: a finalize call under `auto` or `farm-first` prefers the farm, waits at most `farmcore.FarmFirstWait` in all, then runs here.
- G2: the same holds for a farm lost mid-run.
- G3: `beam.gate_host: farm` and `--host farm` still never run here.
- G4: a kept-off language still never runs here.
- G5: one output line says the farm was gone, how long the call waited, and that the run goes here.
- G6: the landing keeps its lock and retry only for a fault this fallback does not settle.
- G7: the texts that state the old rule are updated.
- G8: a farm fault stays no verdict on the code and blames no run of a landing batch.

**Changes and the decision each traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | `finalizeOnFarm` is replaced by `finalizePrefersFarm`; `farmFirst`, `farmPinned`, `localRerunBar`, `failPlacement` and `asksForFarm` follow (`farmchoice.go`, `farmroute.go`, `farmfallback.go`) | G1, and G3 through the narrowed `farmPinned` |
| 2 | One shared wait: `waitedForPeers` in `run.go`, `peerWait`, and its use in `placeRun` and `rerunOnPeer` | G1 ("in all"), G2 |
| 3 | `handOver` marks the peer failed for such a call, so the next peer is tried before this machine | G1, G2 |
| 4 | `runFarm` and `rerunOnPeer` rerun on a peer, then here through `rerunHere`; a rerun that is a farm fault too goes here | G2 |
| 5 | `farmRerun` carries `farmSkips`; `rerunAfterFarm` takes the rerun and held slots | forced by 4 |
| 6 | `goneCause`, and the `waited` argument of `placed` | G5 |
| 7 | `farmsCause` names the cause of peers in `failed` | forced by 3 and 6, since such a peer can read as up and would otherwise give an empty cause |
| 8 | A finalize call's budget re-run may now run here | forced by 1 |
| 9 | Texts in `farmdoc.go`, `budgetdoc.go`, `cli.go`, `beamsetting.go`, `template.yaml` and `docs/gate-farm.md` | G7, each named there |
| 10 | `docs/dotnet-hub.md` | G7, forced by 1: it stated the old rule |
| 11 | Test rows in `farmchoice_test.go` and `farmroute_integration_linux_test.go` | forced by 1 to 4 and 6; the farm-host row holds G3 |

No change traces to no decision. Change 6 also alters the line of `farm-first` calls that are not finalize calls. G5 is not limited to finalize calls, so I count that as licensed.

**Decisions and the changes that build them**
- G1: 1, 2, 3.
- G2: 2, 3, 4, 5.
- G3: 1. `farmPinned` still holds for a finalize call under `farm` (`farmchoice.go:508`).
- G4: no change needed. `noLocalCandidate` still tests `keptOff` first (`farmchoice.go:352`), and every new way here is guarded by `!e.noLocalCandidate()` (`farmroute.go:398`, `:492`, `:513`).
- G5: 6, 7, and the cause text in `runFarm` (`farmroute.go:399`).
- G6: built by 1 to 4 with no landing edit. `gateUntilJudged` retries only calls that still end with no failed run (`finalize_outage.go:41`).
- G7: 9, 10.
- G8: no change needed. `faultedOnFarm`, the farm fault closing line and `failedWithNoFailingRun` are untouched.

**Findings:** none under this lens.

**Outside my lens:** `moveLine` (`farmchoice.go:924-926`) says "since the call's host is farm-first" whenever the choice is farm-first. That is now also printed for a finalize call placed by `auto`.

**Tool calls:** none. **Throwaway repositories:** none.
