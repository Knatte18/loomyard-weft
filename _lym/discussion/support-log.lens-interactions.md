```yaml
lens: interactions
outcome: reported
```

Task: interactions lens, reviewing the record's decisions against each other.

**Findings**

1. **MEDIUM: D3/D5, a freshly started runner can be settled as dead and then still run the script.**
   - D3 writes `running` first and starts the runner afterwards. D5 settles "no live runner and no outcome" as `failed` on any tick.
   - A tick, or a re-exec, between the spawn and the runner's registration settles a live run as failed.
   - The run id check stops only the later settling. No D4 step makes the runner check that the entry still carries its run id, so it goes on to deploy. The orch may meanwhile release the entry again, and the script then runs twice. That breaks D5's "nothing ever starts … again by itself" and D3's "no other action is running".
   - Fix: give the runner a bounded time to claim its run before it reads as dead. After taking both locks, and before the command, it must also check that the entry still carries its run id, and end otherwise.

2. **MEDIUM: D10/D5, "stopped by" has no writer, and a stop after the script ended is undefined.**
   - D10 ends the runner through `runproc`, and D5 says only the runner writes the run record. A killed runner leaves no outcome, so D5 settles it as "the runner ended without an outcome", never as D10's "stopped by".
   - With `replaces_lym`, the entry stays `running` after the runner has recorded success and exited. D10 then has no process to end, and the record does not say whether the deploy settles `done` or failed.
   - Fix: the stop verb writes a stop mark in the run directory before it ends the runner. A recorded outcome wins over the mark, and the verb refuses when an outcome is recorded.

3. **MEDIUM: D3/D7, holding a front task deadlocks, and the cycle check misses it.**
   - D7 lets `holds` name any open task. D3 starts no action while a front task is open in the prime.
   - A held front task waits at `Finalize` for the action, and the action waits for the front task to close. No `depends_on` edge exists, so D3's cycle check passes. An adopt-fix task that is held also keeps the adopt hold standing.
   - Fix: refuse a front task in `holds`.

4. **MEDIUM: D4/D11, the adopt path of `landing.deploy` can run beside an action.**
   - D4's rationale says the land lock keeps `landing.deploy` from running at the same time, and D11 keeps `lym adopt root` as its second caller. `internal/adoptcli/deploy.go` mentions no lock.
   - D3's adopt hold stops only new starts, so an adopt that begins while an action runs deploys beside it.
   - Fix: the adopt deploy takes the land lock, or the record limits the claim to the `Land` row and states the gap.

5. **LOW: D6/D8, the failure instruction tells the orch to take a step D6 refuses.**
   - D8 tells the orch to "release the action again, or to put it to the operator". For an `operator_release` script, D6 refuses the orch that release at every level. PATTERN-refusal-way-forward and D6 both want the operator named.
   - Fix: for such a script, the instruction names only the operator's release.

6. **LOW: D6/D7/D9, slugs stripped by a removal are not covered.**
   - D6 exempts slugs lym strips "at a prune or a rename". An orch's removal of an entry the action waits on also strips the slug. By D6's rule that clears the stamp, while D6's bound says the removal merely ends the wait.
   - D7 does not say that a removed or abandoned held task leaves `holds`. A later write of the action would then be refused for naming "no open task".
   - Fix: state one rule for removal, and check only the slugs a write adds to `holds`.

**Pairs checked**
- D1/D2, script name against the config: held. A script removed after release is not stated, but D3 and D4 can only fail it.
- D1/D9, kind and rendering: held
- D2/D6, `operator_release` turned on or off later: held
- D3/D4, start and locks: broken (1)
- D3/D5, `running` and restart: broken (1)
- D3/D6, start and stamp: held
- D3/D7, front task: broken (3); run places: held; cycle through waits and projects: held
- D4/D5, locks freed before settling: held, since the hold stands until `done`
- D4/D7, parent lock and second read: held. A held run waits with no lock.
- D4/D10, stop during a lock wait: locks freed, outcome text broken (2)
- D4/D11, `Land` row: held; adopt: broken (4)
- D4 with hibernate and pause: held. "Not started" keeps the release, and D3 does not start it again while the pause covers the hub.
- D5/D7, re-exec with held runs: held. Batten passes are single checks, so a held run keeps no pass in flight for its whole wait.
- D5/D9, `running` refuses changes: held, since D5 always settles
- D5/D10, stop after success: broken (2)
- D5 with an adopt takeover: held through the run id
- D6/D7, a draft that holds: held
- D6/D8: broken (5)
- D6/D9, prune and stamp: held; removal: broken (6)
- D7/D9, prune after `done`: held
- D8/D9, D8/D12, D11/D12: held
- Acceptance criteria: D10's "settles it as failed" holds, but its cause text falls under 2. D3, D4 and D5's flow does not cover 1. The others hold.
- Constraints: "cannot deadlock" holds for the lock order, but not for 3.

**Extra calls**
- `internal/battenshed/innerrun.go` (opening) with the pass lines of the dobby and batten docs: my context lacked how long a watch pass lasts, which decides whether held runs block the re-exec.
- `internal/dobbyengine/passpanic.go` and a lock search of `internal/adoptcli/deploy.go`: my context lacked what the re-exec waits for and whether the adopt deploy takes a lock.
