```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning everything the diff's changes force outside the lines it touches. Read-only; no throwaway repository created.

## Affected set, per change

1. **`finalizeOnFarm` removed, `farmPinned` narrowed to host `farm`**
   - Covered: `localRerunBar`, `noLocalCandidate`, `failPlacement`, `asksForFarm`, `farmFirst`, `awaitPeersAhead`, `forgiveReconnected`, and the listener-start line in `run.go`. No reference to the old name is left.
   - Covered: `farmdoc.go`, `budgetdoc.go`, `cli.go`, `beamsetting.go`, the `template.yaml` line, and `docs/dotnet-hub.md`.
   - Not covered: two passages in `docs/gate-farm.md` (findings 2 and 3).
2. **`farmFirst()` is now true for a finalize call under `auto`**
   - Covered: `decideRoute`, `startPendingListener`, `handOver`, `peerFarms`, `weighMachines`, and `placed`.
   - Not covered: the text `moveLine` prints (finding 1) and comments that equate farm-first with the call's host (finding 5).
3. **Wait for peers shared over the call (`peerWait`)**
   - Covered: `placeRun`, `rerunOnPeer`, and the user docs.
   - Not covered: comments that still call it the run's own wait (finding 5).
4. **`goneCause` text and new signature of `farmsCause` and `placed`**
   - Covered: all callers and `TestPlacement`. A search of `internal`, `cmd`, `docs`, `contracts`, `lymnet` and `pattern` found no code that parses this text, and no asserted string that breaks.
5. **Rerun on a peer, then here (`rerunOnPeer`, `rerunAfterFarm`, `rerunHere`, `farmRerun.farmSkips`)**
   - Covered: all callers, `carryFarmSkips`, the closing labels, and `farmdoc.go`.
   - Not covered: the crash-repeat sentence in `docs/gate-farm.md` (finding 3) and "one rerun" comments (finding 5).
6. **Fewer farm faults reach a landing**
   - Covered: `internal/landingshed` (`finalize_outage.go`, `finalize_batchgate.go`, `verifygate.go`, `doc.go`), `internal/verifytree`, `docs/overview.md:2326`, and `pattern/PATTERN-landing.md`. Their texts speak of a gate that judged no code, which still holds under host `farm`.
7. **Rules, stencils and commits**
   - No PATTERN change is declared, and none is needed: `PATTERN-gate-farm`, `PATTERN-gate-slot` and `PATTERN-landing` state no finalize pin.
   - No stencil or spec states the old rule. `contracts/specs/gate-timed-host-spec.md` concerns `--host farm` alone.
   - The commit message matches the diff and carries no trailer. Research reports are dated records, so I left them out.

## Findings

1. **LOW, consistency, `internal/gatecli/farmchoice.go:924`**
   - Summary: a finalize call under `beam.gate_host: auto` can now print a false reason when its wait moves to the farm.
   - Evidence: `weighMachines` sets `placement.FarmFirst = e.farmFirst()` (`farmchoice.go:687`), which is now true for that call. `moveLine` then prints "since the call's host is farm-first" (`farmchoice.go:924-926`), but the host is `auto`.
   - Fix: word the reason so that it holds for both, such as that the call prefers the farm.

2. **LOW, consistency, `docs/gate-farm.md:670`**
   - Summary: the release-wait passage is now false for a finalize call under `auto` or `farm-first`.
   - Evidence: it says "Every other call waits for a release … up to `farmcore.ReleaseWait`", and that past the bound "the call fails naming it". Such a finalize call now has this machine as a candidate. `DecideRoute` therefore stops its wait at `FarmFirstWait` and runs it here (`lymnet/farmcore/route.go:125`).
   - The sentence was already loose for other calls with a local candidate, but the diff adds the landing gate to them. The diff edits the paragraph just above it and leaves this one.
   - Fix: limit the passage to calls that wait on peers alone, and say that a farm-first or finalize call runs here after its two minutes.

3. **LOW, consistency, `docs/gate-farm.md:1028`**
   - Summary: the crash-repeat sentence leaves out the finalize call.
   - Evidence: it says the repeat goes to the same farm machine "when the call keeps off the hub's machine and no other peer is up". A finalize call no longer keeps off the hub's machine. It still repeats on that same machine when no other peer is up, through `rerunOnPeer` and the second `DecideRoute` in `decideRoute` (`farmroute.go:440-443`, `farmchoice.go:485-495`).
   - Fix: name the finalize call that prefers the farm in that sentence.

4. **LOW, consistency, `docs/gate-farm.md:1022`**
   - Summary: "Its rerun of a failed farm attempt goes to another peer…" has lost its subject.
   - Evidence: the diff deleted the line before it, "A call placed by `--host farm` or `beam.gate_host: farm` keeps off the hub's machine the same way." "Its" now follows a sentence about skipped tests.
   - Fix: name the calls in the sentence: one placed by host `farm`, and a finalize call that prefers the farm.

5. **NIT, consistency, `internal/gatecli/farmchoice.go:125`**
   - Summary: doc comments the change made inexact, filed once.
   - The wait is called the run's own, but a finalize call shares it over all its runs: `farmchoice.go:125`, `:514`, `:884`, `farmroute.go:159`, `lymnet/farmcore/route.go:53` and `:59`.
   - Farm-first is described as the call's host, but a finalize call under `auto` sets it too: `farmchoice.go:648`, `lymnet/farmcore/route.go:49`, `internal/gateslot/chooser.go:158`.
   - `rerunOnPeer` is described as "the one rerun", but a run here can now follow it: `farmroute.go:477`.

## Tool calls

1. Searched the repository for the changed output strings and for every mention of farm-first. My context held only the `gatecli` definitions, not all readers and asserters.
2. Searched contracts, pattern files, overview, security doc, `landingshed` and `verifytree` for farm fault and landing gate statements. My context held only parts of those files.
