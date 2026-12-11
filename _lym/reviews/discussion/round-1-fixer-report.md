---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The fix asks D6 to cite the observed attach exit status from tmux(1) or a recorded tmux-tier run. tmux(1) states no exit status for an attach ended by detach-client (man tmux, searched for exit status), and no test runs detach-client against lym reed attach, so no run can be recorded. D6 instead names the 0 exit unverified and leaves it to the tmux-tier criterion's test; the psmux, optional-subcommand, native-Windows and closeOnExit parts are made as proposed."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Round 1 fixer-report — discussion

Every finding is fixed in `_lym/discussion/decision-record.md`, and the round is logged in `_lym/discussion/support-log.md` under Review rounds.

## Changes

- F1: D4's record names the starter's worktree. A dobby that is not the starter leaves the record alone while that worktree exists, and any dobby clears it once that worktree is gone. `exitWorktreeGone` also stops the reflection agent. The Bound now states the starter-owns rule, and criterion 3 gains the non-starter row. On the unverified teardown fact: `internal/pairteardown/teardown.go` ends a pair's session, but I did not trace a beam's teardown, so Open risks names it unverified.
- F2: D2 makes the copy an `internal/friction` function wired as a `LandDeps` seam. The `PATTERN-run-records` Constraints bullet names it as the writer of the hub directory's copies.
- F3: `frictionengine` gains a `runs/<slug>/` scan that returns each note with its slug, and the count, the covered-notes list and the prompt read it. The attempt directory keeps that layout. D5's note list is that scan, with one heading per slug.
- F4: D4 copies the notes, writes the record, starts the agent and then adds the strand's GUID, stopping the strand if that update fails. A record with no strand settles by report or by its deadline, and otherwise waits.
- F5: D4 gains retry state beside the record, read and rewritten through `internal/state`. It backs off from `loom.friction.timeout_min`, doubling up to 24 hours, and a report resets it. The Bound is reworded and D3 lists the retry state.
- F6 and F11: the hand-off runs first in `Call`, before the land lock and the landing check. It polls with `acquireLandLock`'s interval and pause check and gives up after 10 minutes with a warning. D4 releases the lock before it starts an agent.
- F7: the mark lists the names handed on, each added after its rename, and the non-clobbering suffix is gone. Leftover temp files are removed, and the settle also removes a subdirectory that holds only temp files. The Bound is reworded, and criterion 2 says a resume copies only notes the mark lacks.
- F8: the predicate reads only the current row (`Close-Window`, `Land`, `Worktree-Teardown`), and criterion 5 gains the goto row.
- F9: fixed differently, as recorded in the frontmatter's reason.
- F10: D6's Bound says every client viewing the task session is detached, including the operator's terminals and switched-in clients, and that the row's place bounds this. The help criterion says the verb detaches the operator's terminals.
- F12: `lym machine start` is dropped from the predicate's readers.
- F13: D1's Rationale names a live loom driver and a batten pass in flight, and Open risks gains the old batten pass case. On the unverified fact: `internal/battenshed/doc.go` says a Call is one pass. I did not read whether one pass walks from `Run-Shed` straight into `Land`, so the Open risks line stays.

No test was added or changed. The target is a decision record, so the red-check rule does not apply.
Before I read that this round runs no git, I ran one read-only `git status --short` on the worktree root; it touched no `_lym` path.

## Self-check

- fix-consistency, MEDIUM, D2 and D4 disagree on what the lock covers: fixed. D2 now says file work and stopping a settled strand.
- fix-consistency, MEDIUM, and fix-claims, LOW, D1's "hands nothing on twice" overclaims: fixed. Only a clean report archives the notes, and a failed old reflection is the first Open risk.
- fix-consistency, LOW, fix-way-forward, MEDIUM, and fix-proposal, MEDIUM, a starter dobby that stays down blocks the machine's reflection: fixed. Any dobby clears a record whose deadline passed more than 24 hours ago, keeping every note, and Open risks names the hold.
- fix-consistency, LOW, the Scope bullet still read as the history clause: fixed. It now says no reopen while the run stands at that row or a later one.
- fix-consistency, LOW, the support log cited a round 0 that does not exist: fixed. It now cites the Turn 3 lens review.
- fix-consistency, LOW, Scope did not name the retry state: fixed.
- fix-way-forward, LOW, a record with no strand is cleared without stopping its agent: fixed. The Bound says such a clear stops no agent, which may overlap the next reflection once, until its shuttle timeout.
- fix-proposal, LOW, the leaf `internal/friction` function cannot write batten's mark: fixed. It takes the names to skip and reports each rename to a callback that `Land` uses to add the name to the mark.
- fix-claims, MEDIUM, the `exitWorktreeGone` stop may not reach a beam's strand: fixed. D4 says that reach is unverified and that the tidy and describer agents share the limit, and the Open risk now covers a beam whose dobby is up.

## Disputed

None.

## Deferred

None.

## Rulings

None.
