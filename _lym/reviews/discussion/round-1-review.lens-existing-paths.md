```yaml
lens: existing-paths
outcome: reported
```

Task: the existing-paths lens over the test-cut-shed decision record. For each state, file or invariant a decision changes, I traced the code paths that already write, reset or read it.

**Paths traced, per decision**

- D2, Bouncer replay and retire path. `settleUnconverged` at the hard cap runs `retireContinue`, which archives the escalation record. It then calls `escalate`, and `escalateRecording` reads `readEscalation` again. If that read moves into a fact struct filled up front, it holds the pre-retire record. — **breaks**
- D2, Bouncer recorded-escalation replay. `escalateRecording` calls `state()`, and so the LiveRed seam, only when no record exists. `settleUndecided` reads LiveRed only on the auto-accept branch. Filling facts up front calls `env.Harden.LiveRed` on every settle, and can let a live read decide a cause the record already fixed. — **breaks** (the record says nothing about this)
- D2, Bouncer auto-accept. `recordAutoAccept` writes the decision file, then `acceptRound` → `beginSettle`/`settleCirclingAccept` read it back. If the move keeps the write and the read in order inside the caller, it holds. — survives, but only if the caller keeps that order
- D2, Bouncer `Bounces` seam. It is filled by `segmentBounces` in `internal/loomcli/wiring.go:1579`, which reads the status file through `state.ReadJSON`. Today only the CONTINUE/CIRCLING paths call it; filling it up front adds a status read, and a possible failure Warn, on the CONVERGED path. Outcomes are unchanged. — survives, as an untracked change in reads
- D2, waiter `judgeSnapshot`: already pure over `loopSnapshot`; `takeSnapshot` keeps the read order. `loopExitEvidence`/`unmarkedExitCause` read the log and boot id lazily, inside the decision. — survives for `judgeSnapshot`; the lazy-read case is the same class as the first finding
- D2 bound vs `cmd/lym/daemonwakeups_test.go` `unboundedWaitFiles`, which names `drive.go`, `loopwait.go`, `loop.go` and `status.go`. A rule moved into a new file leaves the sub-second-literal scan; the record states no bound for it. — **breaks**, low risk
- D2 bound vs `cmd/lym/verifiedtree_test.go` `planVerifySites`, which needs `loomshed/verifygate.go` and `redfirstgate.go` to call `verifytree.Verify` and hold `Hold:`. The moved red-first verdict makes no verify call. — survives
- D2 bound vs `internal/fslink/linkcalls_enforcement_test.go`'s key `circling.go:os.Link`. A file call stays in place. — survives
- D2 bound vs `internal/shedverbs/seam_enforcement_test.go`'s `ownProcess` file keys. No process call moves. — survives
- D2 vs `cmd/lym/filelength_test.go` ratchet (`bouncer.go` 2272, `drive.go` 1035): the entry is lowered or removed as the test demands. — survives
- D4 vs `cmd/lym/treesitterlink_integration_test.go` `internal/loomshed` entry: a kept `planglyph` slotted-index flow. — survives
- D5 vs `pattern/PATTERN-run-fsm.md` and `pattern/PATTERN-shed-driver.md` test holders: kept under their names. — survives
- D5 vs the linux failed-write tests, `circling_linux_test.go` at tier1, outside D4's tier0 shedadapters flows: kept by D5. — survives
- D3 vs `internal/testkit/shedfake/`, which other packages' tests read: the kit is left unedited. — survives

**Findings**

1. MEDIUM, class `design`. Location: `_lym/discussion/decision-record.md` D2, its "fact struct … caller fills from what it read" sentence and its no-change-of-behaviour bound.
   Summary: D2 has the caller fill the facts before the decision, but in the Bouncer some reads must come after an effect, so a fact struct filled up front changes the outcome.
   Counterexample: a CONTINUE decision at the hard cap. `retireContinue` archives the escalation record (`internal/shedadapters/bouncer.go:1328-1331`, `:1350-1355`), and only then does `escalateRecording` re-read it (`:1663`) and write a fresh hard-cap record. A fact struct holding the pre-retire "escalation exists" would return the old recorded cause and never escalate as hard-cap.
   Likewise, LiveRed is read only on the auto-accept branch and only for a new record (`:1436-1438`, `:1680`, `:1700-1712`; filled by `internal/shedrecipe/entries_bouncer.go:384` → `hardenshed` `Campaign.LiveRed`). Reading it up front changes which seam reads run on replay. That puts the code's "a harvest and a replay settle alike" invariant at risk (`:1289`, `:1483`).
   Fix: D2 states that a fact read after an effect, or read only on one branch, stays lazy or splits the decision at that effect. The no-change review criterion names the replay and retire paths.

2. LOW, class `design`. Location: `_lym/discussion/decision-record.md` D2, the "Bound:" sentence.
   Summary: the bound lists gate, verify-tree, git and file calls, but not the sub-second-literal guard over named wait files. A rule moved out of `internal/sheddriver/drive.go` or `internal/shedverbs/{loopwait,loop,status}.go` into a new file leaves that scan.
   Evidence: `cmd/lym/daemonwakeups_test.go:40, :60-63` (`unboundedWaitFiles`) and the scan at `:103-170`. No sub-second literal sits in those files' decision code today (only `keeperMarkPoll` in `loopwait.go:634`, outside any family), so the risk is low.
   Fix: add the wake-literal guard to the bound, or say that a moved rule carries no duration literal.

I created no throwaway repositories.

Tool calls:
1. Grepped for the LiveRed and Bounces seam fills and for sub-second literals in the watched files: my context did not show who fills the Bouncer seams, or whether the watched files hold such literals.
2. Grepped the Bouncer's LiveRed and Bounces uses and the body of `segmentBounces`: I needed what the `Bounces` seam reads in production.
3. Grepped for the production fill of LiveRed: the second call did not show where the seam is assigned.
