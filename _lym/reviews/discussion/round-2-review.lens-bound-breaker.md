```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens, attacking the record's claims and bounds. No attack gave a BLOCKING break; I found seven smaller ones.

**Claims attacked**

| Claim | Result |
|---|---|
| D2: guard covers `--set`, `--unset`, editor, every layer | held; the preset only writes modules named in the language table, and a reconcile sets no chosen value |
| D3: a dependency on a beam member never starts the action early, bar the stated bound | broken, F-b1 |
| D3: cycle check over hold edges and front tasks, also after a later move under a beam | held; `validateWrite` walks from the entry being written, and a status write is validated too |
| D4: land lock then parent lock cannot deadlock in lym's own steps | held |
| D4: "the parent lock is the one thing every landing, hub pull and parent reset already waits for" | broken, F-b2 |
| D4: at most 40 minutes plus `timeout_min` once the parent lock is held | held (four limits of 10 minutes) |
| D4: waits before that point | no limit is stated while the land lock is held, F-b3 |
| D4: at `timeout_min` the runner ends the script | broken on Windows, F-b4 |
| D4: Linux parent-death signal ends the shell | held; `RunTied` locks the OS thread |
| D4: the second HEAD read catches a commit by hand and a forced lock release | held |
| D5: `proc.KillTree` works with a dead leader | held |
| D5: the re-exec facts (4-minute hold, then a moment with nothing in flight) | held |
| D5: an unclaimed runner is dead after a minute, and nothing runs twice | broken, F-b5 |
| D5, D10: no outcome a stop caused reads as anything but "stopped by" | held; the mark is written before the end, and the runner reads it before it writes |
| D6: the operator can release in the hub view | held; the strand name is in the list the view strips from its child's environment |
| D6: "the stamp covers what the operator saw when they released it" | broken for `depends_on` and `holds`, F-b6 |
| D10: `runproc` ends the runner and its script on Linux and signals nothing on Windows | held |
| Constraints: hibernate and a hub pause "wait for a running script" | broken, F-b7 |
| Constraints: an older lym reads a board that holds an action | held; `Load` refuses only on version and has no kind check |
| Constraints: the plain status `running` is no run status | held; `IsRunStatus` needs the ` · ` separator |
| Constraints: `resetUnderParentLock` makes one attempt | held |
| Constraints: an untracked file still fails `tools/deploy` | held |

**Findings**

**F-b1 — LOW, design, `decision-record.md` D3 (Bound under the `depends_on` refusal)**
- Summary: the bound names an entry moved under a beam or merged into one, but not a plain project that itself becomes a beam after the write.
- Counterexample: the action waits on T, a member of plain project P, which is accepted. P is then started as a beam. T lands into P's branch only, reads done, and the action starts without T's code in the prime.
- Evidence: `internal/boardengine/ownerplan.go:72-76` sets `Beam = true` on an existing project; `internal/boardengine/dependency.go:91` counts any done entry as met.
- Fix: add this case to the bound.

**F-b2 — LOW, design, `decision-record.md` D4 Rationale**
- Summary: a pull does not wait for the parent lock, so `lym fabric pull` in the prime can move HEAD under a running script.
- The second HEAD read then fails a script that succeeded. The record names only a commit by hand and a forced release as such cases. The phrase also clashes with the Constraints, which say the parent reset "never waits".
- Evidence: `internal/fabriccli/weft_verbs.go:380` calls `fab.Pull` with no lock. In `internal/fabricengine`, only `moverecord.go:13` imports `parentlock`, for `ProcessAlive`. I did not read `runHubPull`, the `--hub` form.
- Fix: correct the claim and name a pull beside the commit by hand.

**F-b3 — MEDIUM, design, `decision-record.md` D4 step 2 and its Bound**
- Summary: the runner waits without a limit for the parent lock while it holds the land lock, and no bound or report covers that wait.
- Counterexample: a landing run holds the prime's parent lock through a long gate, or keeps it under a pause of that run alone. The hub pause exit does not apply. Every `Land` row on the hub then polls the land lock without a limit, including rows for beam members, and no line tells the orch.
- Evidence: `internal/battenshed/land.go:204` takes the land lock before it checks the parent branch; `:415-416` polls with bound 0; `internal/parentlock/acquire.go:123-127` has no time limit.
- Fix: free the land lock while waiting for the parent lock, or state the bound and where the wait is seen.

**F-b4 — LOW, design, `decision-record.md` D4 step 7**
- Summary: on Windows the timeout kills the shell alone, so the script's children run on through step 8. They end only when the runner exits, after it has read HEAD and freed both locks.
- Evidence: `internal/verifyrun/run.go`, doc of `Run`: "Elsewhere the cancel kills the shell alone."
- Fix: use a per-child kill-on-close job such as `proc.StartTied`, or say that on Windows the runner frees the locks only once its children are gone.

**F-b5 — LOW, design, `decision-record.md` D5 (dead-runner rule)**
- Summary: a runner that claims just after its minute can run the script while the dobby settles it as failed.
- Interleaving: the host suspends right after the start. On wake the dobby reads "unclaimed, over a minute". The runner claims, passes step 5 while the entry still reads `running`, and starts the script. The dobby then writes `failed`. An orch releases the action again, and the script runs a second time.
- Evidence: the model the record cites closes this gap. In `internal/gatecli/detachfront.go:894-899` the front "claims the run itself so no runner can".
- Fix: let the dobby take the claim itself before it settles an unclaimed run.

**F-b6 — LOW, design, `decision-record.md` D6 Rationale**
- Summary: the stamp names only the script, so a replay can join the operator's stamped release with another machine's change of `depends_on` or `holds`.
- Counterexample: machine B removes a wait from the draft while the operator releases it on machine A. B's write clears a stamp that was not there, so the merge keeps A's stamp and release with B's shorter `depends_on`. The deploy starts without the wait the operator saw.
- Evidence: `internal/entrymerge/entrymerge.go:55-63`: each changed field is applied on its own.
- Fix: let the stamp cover all three fields, or state the bound.

**F-b7 — LOW, design, `decision-record.md` Constraints (hibernate bullet)**
- Summary: hibernate and a hub pause do not wait for a running script to end; they give up after ten minutes.
- With the default 60-minute timeout, a hibernate requested during a script fails, and a hub stop goes on unconfirmed.
- Evidence: `internal/hibernateengine/watch.go:30-31` and `:532-534`; `:112-113` fails the request; `internal/beamcli/hubstop.go:248-259` records the reason and goes on.
- Fix: state the ten-minute limit and both outcomes.

**Tool calls**
1. Callers of `Pull`, the prime lock and `parentlock`: my context lacked who pulls the prime and under which lock.
2. The confirmation constants and uses of `ConfirmationTimedOut`: my context lacked the limit and the result of a timeout.
3. `Store.Load` and `IsRunStatus`: my context lacked how an unknown kind and a plain `running` are read.
4. The hub view's child environment and `update-plugins.sh`: my context lacked whether the view strips the strand name.
5. `catchup.go` and its wiring: my context lacked whether the catch-up pulls the prime's code; what I read showed no such pull.
6. The `lym fabric pull` verb, `moverecord.go`, `ownerplan.go` and `hubstop.go`: my context lacked the pull's locking, the project-to-beam change and the hub stop after a timeout.

I created no throwaway repository.
