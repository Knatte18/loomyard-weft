```yaml
lens: existing-paths
outcome: reported
```

Task: trace the record's changes against the code paths that already write, reset or read the same state.

**Findings**

1. **BLOCKING, D4 (steps 1–4): a paused hub can never settle while a runner waits for the parent lock.**
   - The runner takes the land lock, then waits for the parent lock "without a limit". It checks for a pause only once it holds both.
   - A paused landing keeps its parent lock: `internal/battenshed/innerrun_parentlock.go` releases nothing while a pause covers the holder.
   - `confirmed` in `internal/hibernateengine/watch.go` refuses while the land lock is held, and `PauseHub` uses the same confirmation.
   - So the paused run holds the parent lock, the runner holds the land lock, and hibernate waits for the land lock. Nothing ends that. The two waits in steps 3 and 4 also ignore a pause for up to 10 minutes each.
   - Fix: a pause seen in any wait before the script starts frees both locks and ends as "not started". `parentlock`'s `Waiter.Paused` seam already ends an acquire this way.

2. **BLOCKING, D9/D6: `set-status` on a `running` action is not covered.**
   - D9 refuses removal, rename and changes of `script`, `depends_on` and `holds`. It is silent on status, and `Store.SetStatus` is an open verb that `upsert` and `merge` also reach.
   - Null on a running action releases it. D3's "no other action is `running`" then passes, a second run starts, and the first outcome is dropped as a stale run id. That runs the script twice, which D5 rules out.
   - `done` set by an orch on any action, draft or failed included, meets every dependent and lifts every hold without the script having run. For an `operator_release` script that goes around D6.
   - Fix: only the settling writes `running`, `failed` and `done`, and every status write by hand on a running action is refused.

3. **BLOCKING, D1/D7: rules checked on every write can block the settling.**
   - `Store.SetStatus` runs `validateWrite` over the whole entry, and `internal/boardengine/replay.go` runs `normalizeTask` and `validateWrite` again on added entries.
   - D1 refuses a write whose `script` the config does not name. D7 refuses one whose `holds` names no open task.
   - If the operator renames the script in config, or a held task is removed or abandoned, the settling write is refused. The action then stays `running`, or its other writes fail.
   - Fix: check both only when the write changes that field. State what a start does when the script is gone from config; the record does not say.

4. **MEDIUM, D7: nothing decides that `holds` follows a removed, pruned or renamed task.**
   - `Store.Prune` strips gone slugs from `depends_on`, `ahead_of` and `order` only.
   - D6 presumes such stripping happens, but no decision makes it so for `holds`. A stale slug would trip finding 3, and a renamed task would lose its hold without notice.
   - Fix: say that prune, removal, merge and rename treat `holds` as they treat `depends_on`.

5. **LOW, D3: "in order of release" has no stamp to read.** `Queued` in `internal/boardengine/queue.go`, which decides the `released` stamp, accepts only tasks. The record should say that an action gets the stamp but takes no place in the task queue.

6. **LOW, D4: hibernate's refusal would name the wrong cause.** Its land-lock seam is documented as "a Land row holds the land lock", so with an action running the wait reason may point at a landing. I did not read the reason text itself.

**Paths traced**

- D1: handles, README sections and older builds: survive, named in the record. Replay and `SetStatus` validation: break (3).
- D2: the `lym config` guard: survives. The `set-hub-wide-key` row: survives through the new row.
- D3: pause, adopt hold, catch-up and front task: survive. Release stamp: undecided (5). Status set by hand: breaks (2).
- D4: `Land` row, hub pull, parent reset, dead-owner takeover: survive. Forced lock release: caught by the second HEAD read. Batten's idle lock release: survives, since it reads only the child's own run. Pause, hibernate and `PauseHub`: break (1).
- D4: `lym adopt`'s `landing.deploy`: I saw no lock in the matching lines of `internal/adoptcli/deploy.go`. It runs only while this machine takes over the prime, when no local action should be running, so it survives.
- D5: dobby re-exec, takeover and a killed runner: survive. A status set by hand: breaks (2).
- D6: draft rule and prune stripping: survive. `set-status done`: breaks (2).
- D7: queue join, batch take, gather wait, fixer re-entry and `landHeld`: survive. Prune, removal and rename: undecided (4).
- D8: relay kinds and event importance: survive.
- D9: prune at every landing: survives through the 7 days. Status writes: break (2).
- D10: `runproc` end calls: survive.
- D11: no path changes.

**Calls made**

1. `innerrun_parentlock.go` and a grep of `adoptcli/deploy.go`: my context had neither the idle release nor adopt's deploy code.
2. `store.go` (`Prune`, `SetStatus`) and parts of `replay.go`: my context had only summaries of them.
3. A grep for task-only kind checks and `HubOwner` users: my context lacked both lists.
4. `landingparentlock.go`, parent-lock readers and hibernate's land-lock use: my context showed only the probe, not what reads it.
