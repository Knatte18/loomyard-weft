```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1, F9 and F14 changes. There are four findings.

1. **MEDIUM**: `internal/beamcli/cli.go` `InstallNetworkGate` (F1). A cancel during a hub-wide pause can no longer free a run whose dobby pass is held at the gate.
   - `pauserecord.Network` waits with `context.Background()` (`hold.go:456`), so neither the pass's cancel watch nor `ctx` can end the wait.
   - The cancel's `End` leaves the in-process record alone, and the pass keeps its locks, so `TakeBattenLocks` should report them busy until the pause is resumed.
   - Before this change that wait sat in a batten process the cancel could end.
   - The `summary.md` Open risks bullets do not mention it. Their "blocked in a child" bullet is a different case, and "running the cancel again finishes it" does not hold while the pause stands.

2. **MEDIUM**: `internal/battencli/bootstrapchild.go`, doc comment on `runBootstrapChild`. "a cancel that ended ctx has already ended the run's processes" is false.
   - `endPassOnCancel` ends `ctx` as soon as the cancel lock is held (`inprocess.go`).
   - The cancel takes that lock before `EndForCancel` runs.
   - The real reason for the check is that a child started after the cancel's end would be left running.
   - The same window remains for up to `cancelWatchCeiling` before the watch notices. A child started then, after `End`, is no longer killed by the context as it was before F14.

3. **LOW**: `summary.md` "A hub-wide pause holds the running passes". The exemptions on the gate are process-wide, so they cover the passes too.
   - The hibernate carrier runs in a goroutine of the prime's dobby and calls `SetGateExempt` for its entry around the wake reconcile (`hibernateengine/wake.go:92`, `hibernatecli/deps.go:146`).
   - While that stands, every pass and the dobby loop pass that hub entry. The Open risks bullet names only the admission case.

4. **LOW**: `bootstrapchild.go` `proc.Detach(cmd)`. A hand-run `lym batten run` no longer passes Ctrl-C to its bootstrap child.
   - The child is now in its own session, so an interrupted pass leaves it running.
   - It stays registered, so a cancel still reaches it. No doc or summary says this changed.

On the review's unverified point about the dobby's own loop: I found no hibernate deadlock. `Carrier.Tick` runs its sequence in a goroutine, so it can lift its entry while the loop waits at the gate. The loop does block while a hub pause stands, and then it takes up no new hibernate request until the loop is free.

Both new tests are valid. Each was seen failing with its defect in place, and the F1 test only after its rewrite. I created no throwaway repositories.

Tool calls (5):
1. Read `remoteteardown.go` and searched for the gate-exemption callers: my context lacked who calls `SetGateExempt*` in the dobby process.
2. Read `NewDobbyCarrier`, `watch.go` and the `dobbydeps.go` carrier wiring: the hibernate path was not in context.
3. Searched `pushsummary.go`, `catchupwait.go` and hub-pause mentions: the dobby loop's gated steps were not in context.
4. Searched `hibernateengine` for goroutines and `primeTick`: needed to tell whether the carrier blocks with the loop.
5. Read `carrier.go` `Tick` and `watch.go` `awaitWake`: to confirm the sequence runs in its own goroutine.
