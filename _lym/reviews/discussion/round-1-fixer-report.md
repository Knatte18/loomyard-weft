---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed rule lets every outcome recorded without a mark win. A stop that lands between the runner's read of the mark and its write of \"not started\" would then lose, and the action would start again. D5 therefore lets a stop mark win over \"not started\"; the rest is as proposed."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed model, internal/shedverbs/loop.go:296-299, logs a warning and goes on when the named job cannot be held. On Windows the stop verb would then end nothing, so D4 has such a runner end as failed before it takes a lock. The unverified fact is settled: proc.Detach sets no breakaway flag (internal/proc/proc_windows.go) and the job admits only a start with that flag (internal/proc/namedjob_windows.go), so a farm listener started by internal/gatecli/pair.go ends with the runner, which D10 states."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The proposed edge runs from every action, a done one included. A done action stays on the board for 7 days and the cycle walk covers every stored entry (validateWrite in internal/boardengine/store.go), so a front task with a met wait on it would be refused. Both edges of D3 count only for an action that is not done. A draft front task counts too, since its later release is no write of a wait."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Fixer report, round 1

All 17 findings are fixed, in `_lym/discussion/decision-record.md`.
`_lym/discussion/support-log.md` got a round 1 entry and an updated ledger answer on when a deploy is done.
The round changed no code and no test, so no gate ran.

## Changes

- F1: D3 refuses a `depends_on` entry under an open beam and names the outermost open beam; the bound and a criterion row are added.
- F2: D4 step 5 reads the front tasks, the adopt hold and the script's config with both locks held; the "not started" sentence and the D4 criterion follow.
- F3 (fixed differently): D4 has the runner read the stop mark before step 7 and before any outcome; D5 settles a mark only over a dead runner, and a mark wins over "not started".
- F4 (fixed differently): D4, D5 and D10 name the process ends per platform with their evidence; a runner that cannot hold its Windows job ends as failed.
  The note on `verifyrun.RunTied` now says it ties the script on Linux only.
- F5: D2 covers the whole module, every layer and the editor; its criterion and the plan-writer note follow.
- F6: the Bound of D6 states that an action's script passes as the operator; D2 refers to it, and the overview's review line asks for the advice.
- F7: D9 lets the board's own rewrites through on a running action, with the prune in the criterion.
- F8: D9 refuses changes of `script`, `depends_on` and `holds` on a done action, and D6 says where the stamp rule applies.
- F9: the `tools/deploy` constraint covers untracked files, and the worked example says to keep the prime free of them.
- F10 (fixed differently): the cycle check of D3 counts actions that are not done as waiting for the prime's front tasks, with a criterion row.
- F11: D6 has every release write the stamp anew, with the script's name in it, and two criterion rows.
  Added beside the proposal: the operator's own change of `script` puts the new name in the stamp, since D6 exempts the operator's changes from the draft rule.
- F12: D5 ends the wait for the re-exec after 30 minutes and states what can delay it, with a criterion row.
- F13: D10 refuses a stop on another machine and names the right one.
- F14: the lock-order constraint covers the pusher's parent reset.
- F15: the constraint covers a script that waits for its own runner, and the overview's review line tells authors to avoid it.
- F16: D4 says what the runner does where no scope starts.
- F17: three review lines are added, and one more for the Windows job and the refusal on another machine.

## Self-check

- fix-consistency, LOW, "never hold a start" contradicts the start condition: fixed in D3.
- fix-consistency, LOW, the ledger lacks the 30-minute limit: fixed in the support log.
- fix-consistency, LOW, D3 does not exempt the board's own rewrites from the beam refusal: fixed in D3, with the merge added to the bound.
- fix-claims, LOW, "nothing is left to end" on Windows is unconditional: fixed in D5, and D4 ends a runner without a job.
- fix-proposal, MEDIUM, the cycle edges cover done actions: fixed in D3.
- fix-proposal, LOW, a stop can lose to "not started": fixed in D5.
- fix-proposal, LOW, no outcome when the Windows job cannot be held: fixed in D4.
- fix-way-forward, LOW, the stop verb has no result without a job: fixed by the same change in D4.

Every fork returned a report, and none created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
