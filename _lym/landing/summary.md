# Add lym board triage start and release-offers verbs

The triage agent now starts through a new verb, `lym board triage start`, and the dobby concludes the agent from the record that verb writes.
The offer step of `internal/autonomyengine` now reads its drafts from a second new verb, `lym board release-offers`.
Both verbs let the autonomy module run these board steps as lym children, and today's steps keep working through them.

## What changes

- `internal/triageagent` is new.
  It holds the agent's prompt, spec, start, shuttle and record, taken out of `internal/dobbyengine`.
  The record carries the notes with their new and due marks, the sweep flag, the level, the strand's GUID and name,
  the start time, the deadline, the attempt directory, the release flag and each note's waits.
  It also carries the owed hand-on once the agent ended, the mark that the hand-on was mailed and the mark that the record ended.
- `lym board triage start` takes `{notes, sweep?, level?}`.
  - It refuses a run agent's session, any machine but the worktree's owner machine, a payload listing a slug twice,
    and a worktree whose own level gives the module no `note-to-task` step (`worktree-level`).
  - It refuses a worktree that is neither the prime nor a beam, since only their dobbies conclude a triage agent.
  - It refuses while any triage record stands, `agent-live` while the strand lives and `agent-ended` once it ended.
    An owed hand-on is so never overwritten.
  - It reads each listed note again and leaves out, naming each under `left_out`, a note whose `note-to-task` cell at its own level
    does not answer `module`, one no longer open under the worktree's beam, a Sketch, a parked note,
    a note with outsider text or `triage_skip`, a feature note the operator keeps and a note titled `Decision for <slug>:`.
  - It refuses with `no-note` only when no note is left, and starts the agent over the others.
- The dobby concludes the agent from that record.
  - Past the deadline, moved out by usage-limit waits as before, it ends the agent, owes the line's hand-on and mails it once.
    The mailed mark is written to the record, so a retry or a restart mails nothing twice.
    A conclusion step that fails is tried again on later ticks and logged once per episode.
    A report that does not read waits for the deadline.
  - An agent an older build left in the state record's triage-agent entry is concluded from that entry alone, and the bare record beside it goes with it.
    A record with no such entry that does not decode, or lacks the deadline or the attempt directory, is removed with no mail.
  - The dobby no longer keeps a triage agent entry of its own.
  - `boardengine`'s `TriageRecord` is now a read view of that record with an `Ended` field.
    The dobby marks the record ended before it stops the strand, and `checkTriageStrand` refuses the strand's writes from then on.
    Before, the record was removed at the end, so a strand whose stop failed could write nothing only by that removal.
- The dobby's own triage step runs the verb as a child (`internal/beamcli/lymchild.go`, logged and bounded by a timeout),
  where `note-to-task` answers `module`.
  - A triage line refused with `agent-live` stays unposted with its notes fresh.
    One refused with `no-note` is dropped and not mailed, since the next board read no longer covers those notes.
    Any other refusal posts the line with the refusal quoted;
    for `worktree-level` the posted line asks the operator for proposals.
  - A sweep line refused with `agent-live` records nothing.
    Any other refusal records its notes as swept, and logs it except for `no-note`.
  The hand-on goes out by the path it takes today.
- `lym board release-offers` is read-only and takes no payload.
  It prints `offers`, the releases today's `planOffers` and `offerDrafts` would offer,
  `drafts`, every draft task or project with a draft member, and `parked`, those a park holds.
  Each offer with its tasks, `depends_on`, `waits`, the module-sharing tasks that run or stand released, and the `revised` time of the slug and each task.
- An offer is now compared by `revised` instead of a digest.
  This covers the draft's `revised`, and for a project's offer the project's and each draft member's.
  The relay record keeps its `fingerprint` JSON key; the next read converts each stored fingerprint to the `revised` values of its first read,
  so no standing draft is offered again.
- `internal/dobbyengine/seam_enforcement_test.go` gains the allowlist line for `internal/triageagent`.
  `internal/battencli`, `internal/hubgeom`, `internal/retrocli`, `docs/overview.md`, the triage-agent stencil header and `PATTERN-sole-parsers` follow the move.

## Design decisions

- The agent started by the verb may be started over notes the dobby's own line would have left out, such as notes a live run covers.
  The agent's prompt and the board's refusals bound what it writes.
- The module promotes and releases nothing itself.
  The triage agent it starts promotes notes and releases the tasks it makes where `release-draft` allows it,
  and every other draft goes to the orch through the offers.
- Only a refusal over a record whose strand is live, or the `no-note` refusal, drops the line.
  A refusal over a record whose strand has ended is a failed verb, and its line goes to the orch with the refusal quoted.
- The refusal of a worktree that is neither the prime nor a beam stays, though the verb's bound does not list it.
  Without it the record of an agent started elsewhere would never be concluded.

## To check by hand

- `triageWorktree` in `internal/boardcli/triagestart.go`: the refusal above is outside the bound the verb's description states.
  Confirm it is acceptable, or decide that the verb may start an agent in such a worktree.
- Nothing was run against a live hub: the verbs were exercised by the `boardcli` and `dobbyengine` tests, not by a real triage agent over a real board.

Closes no issue.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
