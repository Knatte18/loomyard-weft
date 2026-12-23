```yaml
lens: bound-breaker
outcome: reported
```

Task: break the record's claims and bounds.

**Findings**

1. **MEDIUM, D5 with D7: the re-exec that settles a `replaces_lym` success may depend on runs the action itself holds.**
   - The dobby re-execs only with no pass in flight (`reexechold.go`, `internal/dobbyengine/doc.go`).
   - After the 4-minute bound it starts passes again and waits for a free moment.
   - `Run-Shed` polls its child inside one `Call` (`innerrun_parentlock.go`: "across the checks of one Call"), so the pass of a held run waiting at `Finalize` can itself be in flight.
   - Counterexample: T is held by A, and A's deploy succeeds. T's pass is in flight, so there is no re-exec, A stays `running`, and T stays held. Overlapping passes of several runs widen the gap.
   - I did not find how long a pass may last. If passes end at a short bound, this is a long delay, not a deadlock.
   - The record states no bound on the settle wait. It should hold new passes for this re-exec until it happens, or state the pass bound.

2. **MEDIUM, D5 and D6: the dobby carries the strand name of whoever started it, so its own writes can be refused.**
   - `lymchild.go` says the dobby's environment can hold "the session that started the dobby", for example an orch that ran `lym beam start`.
   - "Not started" sets the status back to empty, which is a release. D6 refuses a release of an `operator_release` script "from every session with a strand name".
   - Counterexample: an orch starts the dobby, a pause covers the hub at D4 step 2, and the settling write is refused. The entry then stays `running`.
   - The converse also fails: a dobby started from the operator's shell has no strand name, so its writes read as the operator's.
   - Say that the settling write is lym's own, passes the release guard, and never sets the operator stamp.

3. **MEDIUM, D4 step 6 and Constraints ("a killed runner blocks no landing"): the script can outlive a killed runner, after the locks are free.**
   - `RunTied` gives only the shell a parent-death SIGKILL. Its children get none.
   - `update-plugins.sh` execs `go run`, which starts the built deploy and a gate call as children.
   - Counterexample: the runner is OOM-killed. `go run` dies and the deploy binary goes on. Both locks free, landings move HEAD, and the entry settles as `failed`. The orch or operator releases it again while the first deploy may still be installing.
   - The record says "tied to its own life" with no bound. It should have the dobby end the recorded process group before it settles a dead runner, or state the bound.

4. **MEDIUM, D4 rationale: "The land lock keeps a `Land` row's pull and `landing.deploy` from running at the same time" is false for `lym adopt`.**
   - `internal/adoptcli/deploy.go` runs `landing.deploy` through `deps.RunDeploy`. The parts I read take no lock, and the only `LandLock` users in the tree are `battencli`, `shedrun` and `hibernatecli`.
   - D3 holds an action's start under an adopt hold, but not one already running.
   - Counterexample: an action deploys, and `lym adopt root` runs on the same machine. Two deploys run in the prime at once.
   - Adopt should wait for the land lock, or the claim should be narrowed to the `Land` row.

5. **MEDIUM, D7 and Constraints: "every machine runs the new release" does not cover drivers already running.**
   - Counterexample: a run's driver started on the old lym reaches `Finalize` after the install. It has no hold code, so a held task lands. An old batch leader also takes a held run into its batch.
   - The constraint should also require that drivers started before the release have ended or restarted before the first hold.

6. **LOW, D4 bound: "at most its own `timeout_min` plus the two waits" omits two steps.**
   - Step 3 also waits for the prime lock, which has its own bound (`primeLockWaitBound`), and then runs a pull for which the record gives no timeout.
   - Both happen with the parent lock held. Add them to the bound, or give the pull a timeout.

7. **LOW, D7: "refused when a slug in it is no open task" can block later writes.**
   - Counterexample: a held task lands anyway through the stated GitHub-merge gap, or is removed. The stored `holds` then names no open task, and a later unrelated write of the action fails validation.
   - `Store.Prune` strips `depends_on`, `ahead_of` and `order` only, so `holds` keeps the slug. Check only newly added slugs, and have prune, removal and rename maintain `holds`.

8. **LOW, D1 rationale: "without being able to run arbitrary commands in the prime" overstates.**
   - `./update-plugins.sh` is a tracked file, so a landed change can change what a named script does. An orch can release a script without `operator_release`.
   - The config fixes the command line, not the code behind it. State that.

**Claims attacked**
- Land lock, then parent lock, cannot deadlock: held. No taker of the land lock was found that already holds the parent lock.
- A dead owner's parent lock passes on: held, but see 3.
- Hibernate waits on the land lock: held. Step 2 covers the gap before the lock is taken.
- The second HEAD read catches hand commits and forced releases: held for a HEAD that differs at the end.
- The land lock excludes `landing.deploy`: broken (4).
- The landing block's bound: broken (6).
- The runner survives the binary replacement: held.
- The settle rule under a two-reading watcher: held, since D5 compares directly.
- `replaces_lym` settling always comes: not shown (1).
- A stale run id cannot settle a newer run: held.
- "Not started" keeps the release: broken (2).
- The operator stamp survives a prune and falls on an agent's edit: held.
- A held run is in no batch: held on new drivers, broken on old ones (5).
- The cycle check covers holds: held.
- The release gate does not wait for the runner's lock: held. `gatecli/runparentlock.go` only reads whether a run holds it, and reads none for the prime.
- The config guard's bound: held as stated.

**Calls**
- `internal/adoptcli/deploy.go` and `internal/gatecli/runparentlock.go`: whether they take the locks; the context held only their names.
- `internal/verifyrun/run.go` and `internal/selfexec/selfexec.go`: what the tie and the watcher do; only signatures were known.
- `internal/battenshed/innerrun_parentlock.go`, `Store.Prune` and the force-release callers: who else frees the lock and what prune strips; not in context.
- Strand-name uses and `originreconcilemoves.go`: whose name a dobby write carries and what moves the prime; not in context.
- `internal/beamcli/dobbypass.go` and the dobby's docs: how long a pass is in flight; not in context, and not settled.
- `primelockwait.go`, the rest of `land.go`, `SpawnDetached` and `lymchild.go`: the prime lock's bound and the dobby's inherited environment; not in context.
