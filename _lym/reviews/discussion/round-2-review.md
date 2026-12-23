---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
---

# Discussion review, round 2

All 17 prior findings are resolved in the record's text.
The four lens forks and the handler found no BLOCKING defect.
This round is incremental, so a new finding may only be BLOCKING and on a changed hunk.
The smaller defects found are listed under `## Rejected` for that reason alone where the entry says "true", and not because they are wrong.

## Prior findings

- F1: D3 refuses a wait on an entry under an open beam and names the outermost beam; the D3 criterion has the row.
- F2: D4 step 5 reads the front task, the adopt hold and the script's config again under both locks, each with an outcome.
- F3: the runner reads the stop mark before the script and before every outcome.
  The fixer's departure holds: D5 lets a stop mark win over "not started", so a stopped action does not start again.
- F4: `KillTree` in `internal/proc/tied_linux.go` does kill a group whose leader is dead, and the Windows ends go through the named job.
  The departure holds: `internal/shedverbs/loop.go` only warns when it cannot hold its job, and D4 fails instead.
- F5: D2 covers the editor and every layer, and the note says the existing function is called only for `--set` and `--unset`.
- F6: the script's pass as the operator is a stated bound in D6, referred to from D2.
- F7, F8: D9 lets the board's own rewrites through and refuses edits of a done action.
- F9: the untracked-file case matches `dirtyError` in `tools/deploy/main.go`.
- F10: both edges count only for an action that is not done.
  The departure holds, since `validateWrite` walks every stored entry.
- F11: the stamp names its script, and every release writes it anew.
- F12: the re-exec wait ends after 30 minutes, and its facts match `internal/dobbyengine/reexechold.go`.
- F13: D10 refuses on another machine.
- F14: the constraint matches `resetUnderParentLock`, which makes one attempt.
- F15, F16, F17: the constraint, the no-scope case and the three review criteria are in place.

## Focus questions

- Waits: through the paths the record allows at the write, an action starts with the awaited code in the prime, and a prune of a done entry leaves the wait met.
  The later board changes that break this are a merge, a move under a beam and a project that becomes a beam; the record states only part of them (see below).
- Runner steps: a pause, a front task, an adopt hold and a removed script each have an outcome, and the re-exec wait has an end.
  The parent lock wait has none, and `operator_release` turned on during the wait has no outcome (see below).
- State changes: each status has one outcome for a stop, an edit and a local board rewrite.
  A stopped run is never recorded as a success.
  A second run needs a late claim or a stale board after a sleep, and then a new release by hand (see below).
- Process ends: the claims hold on Linux and on Windows, with a live and a dead leader, except the timeout on Windows (see below).
- Attack surface: `--set`, `--unset`, the editor, a reconcile and a lym call by a running script each have a stated bound.
- Locks: the order cannot deadlock in lym's own steps, and the pusher's reset and the untracked file are stated.

## Rejected

- Merge drops the waits and holds of the removed entry (lens:interactions, lens:existing-paths): true, but MEDIUM, so it cannot be raised this round.
  `MergeTasks` in `internal/boardengine/store.go` strips the removed slug and points nothing at the kept entry.
  The last sentence of D3's bound is therefore wrong for a merge: the wait ends at the merge, not at the landing.
  A task's `depends_on` already behaves this way.
- The runner does not write the landings a dead batch leader's move mark owes (lens:walkthrough): true as a gap, but MEDIUM and on an unchanged line of D4.
  A push made before the backstop makes `Backstop` in `internal/landingqueue/queue.go` skip that landing.
  A member's own Finalize then finds its work on the parent and settles it through `landHeld`.
- Step 5 gives no outcome for an `operator_release` turned on during the lock wait (lens:interactions, lens:walkthrough): true, but it needs the operator to change the config within one wait; below BLOCKING.
- Step 5 does not check the prime's owner or an owed catch-up again (lens:interactions): true, but it needs a sleep and an adopt within one lock wait, and then a new release on the other machine; below BLOCKING.
- The wait for the parent lock holds the land lock with no limit and no report (lens:bound-breaker): true, but MEDIUM and on an unchanged line; `lym action stop` and a hub pause both end it.
- A runner that claims just after its minute can run while the dobby settles it as failed (lens:bound-breaker): true, but LOW; the window is narrow, and a second run still needs a release by hand.
- A stop before the runner is registered ends nothing until the lock wait ends (lens:interactions): true, but LOW; no script runs.
- On Windows the timeout ends the shell alone (lens:bound-breaker): true by the doc of `Run` in `internal/verifyrun/run.go`, but LOW; the children end with the runner.
- A replay can join a stamped release with another machine's change of `depends_on` or `holds`, or change a running action (lens:bound-breaker, lens:existing-paths): true, but LOW; it needs two machines to write one entry at the same time.
- A plain project that becomes a beam after the write is missing from D3's bound (lens:bound-breaker): true, but LOW; it is the same kind of case as the stated move under a beam.
- A plain `lym fabric pull` takes no parent lock (lens:bound-breaker, lens:walkthrough): true by `internal/fabriccli/weft_verbs.go`, but LOW; the second read of HEAD ends that run as failed.
- Hibernate and a hub pause give up after ten minutes rather than wait for the script (lens:bound-breaker): true by `confirmRereads` in `internal/hibernateengine/watch.go`, but LOW and on an unchanged line.
- A takeover ends the runner on the old machine (lens:existing-paths): LOW and on an unchanged line; D5 settles the run as failed with an unknown outcome either way.
