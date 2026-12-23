```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end on one concrete case and check the end state against its stated purpose.

**Findings**

1. **MEDIUM, D10 with D5: nothing carries "stopped by <caller>" to the dobby.**
   - Case: an orch runs `lym action stop deploy` mid-script. `runproc` ends the runner and its script, so the runner never reaches step 7 and writes no outcome.
   - At the next tick the dobby finds no live runner and no outcome. D5 then settles it as `failed`, "the runner ended without an outcome". D10 promises "stopped by" and the caller.
   - D5 says the runner writes only its own record, and no step has the stop verb write anything. The end state (failed, locks freed) holds; the stated reason cannot be produced.
   - Fix: the verb writes a stop request with the caller into the run directory before it ends the runner, and D5's settling reads it.

2. **MEDIUM, D3 with D5: a run can settle as failed before its runner has registered.**
   - Case: the dobby writes `running` with run id r1, then starts the detached runner. The runner must start, move into its own scope and write its record. A tick in that gap sees no live runner and no outcome, which D5 settles as `failed`.
   - The runner then goes on, takes both locks and runs the deploy, while the board says failed and the orch may release it again.
   - The run-id check does not help: the early settlement judges r1 itself.
   - Fix: the dobby records the runner's pid and start time at the spawn, or allows a claim bound, as `internal/gatecli/detachfront.go` does with `claimBound`. The runner should also check that the entry still carries its run id before step 6.
   - The settling must read liveness before the outcome. Otherwise a runner that finishes between the two reads is judged as having none.

3. **MEDIUM, D7: "refused when a slug in it is no open task" can block later writes of the same action.**
   - Case: `holds: [peer-join]`, and `peer-join` lands through D7's own bound (a late hold, or a merge on GitHub), or is removed. The entry still names a slug that is done or gone.
   - Every later write is then judged against it: an operator's brief edit, the release, the dobby's `running` write or its settling. If the rule runs on each write, as the board's validation does, the action can never start or settle.
   - Fix: check only slugs the write adds, and let a landed or missing slug in `holds` count as nothing to hold.

4. **LOW, D9: the 7-day prune has no time to count from.**
   - Case: the deploy settles `done`. D5 keeps the status and the commit; D1's fields hold no settling time. Prune then cannot tell day 1 from day 8.
   - Fix: D5 stamps the settling time on the entry.

5. **LOW, D5 "not started" with D6: returning to the empty status looks like a release.**
   - Case: an `operator_release` deploy meets a pause at step 2, and the dobby sets the status from `running` to empty. D6 refuses a release from every session with a strand name.
   - The record does not say that the dobby's settling write is exempt. If it is not, the action stays `running` with no runner.
   - Fix: name the settling write as no release.

**Decisions walked**

- D1: create `{"kind":"action","script":"deploy"}` as an orch. Met: draft, handle A1.
- D2: an orch at `full` writes `operator_release: false`. Met: refused.
- D3: A1 waits on T, and T's Finalize marks it done. Start conditions met; the start has the gap in finding 2.
- D4: T's `Land` row holds the land lock when A1 starts. Met: the runner waits, then takes the parent lock, pulls, waits for the push and runs. A landing tried meanwhile queues. A hand commit is caught by the second HEAD read.
- D5: the deploy renames the binary and exits 0. Met: the entry stays `running` until the re-exec. A held run does not block that re-exec, since its batten pass yields when a check ends nothing. The killed-runner and takeover cases are met.
- D6: the operator releases, then an orch changes `script`. Met: stamp cleared, draft again. See finding 5 for the pause case.
- D7: a hold written while a batch gates. Met: `landPrefix` asks `stands` again right before the move, so a held member is left out and the chain rebuilt; the leader is covered by D7's own read under the lock. See finding 3.
- D8: exit code 1 on an `operator_release` script. Met: the relay line has the log and commit, and the knock-off carries no output.
- D9: a landing prunes right after A1 is done. Intent met, but not implementable as written; see finding 4.
- D10: stop during the script. Processes ended and locks freed; the reason is not met, see finding 1.
- D11: a landing with `landing.deploy` set while an action runs. Met: `Land` polls the land lock and runs afterwards.
- D12: glossary lines. Met.

**Tool calls**

- `internal/battenshed/innerrun.go` and "in flight" lines of `internal/dobbyengine`: to see whether a held run keeps a pass in flight and so blocks the re-exec D5 waits for; my context lacked the pass's yield behaviour.
- `internal/battenshed/doc.go`, `internal/dobbyengine/doc.go` and `leadBatch`/`landPrefix` in `internal/landingshed/finalize_batch.go`: to see whether a batch re-checks its members right before the move; my context held only the taking of a batch.
