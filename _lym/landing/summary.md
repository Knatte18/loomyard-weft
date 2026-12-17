# Revive names each session it leaves stopped and tells its run's orch

`lym tender revive` gives its carry-on line only to a session stalled on an API error whose pane can take input.
It passed over a session behind a draft, or one waiting on an unanswered question, with a bare state or refusal in its report, and told no one else.
Such a stop could stand unseen.

Revive's guard is unchanged, and it types nothing new into any pane.
What changes is that the sessions it leaves stopped are now visible.

## Changes

- `internal/tenderengine/stopped.go`, `resume.go`: the revive report gains `stopped`, one entry per session left stopped, with its strand, slug, reason and `way_out`.
  - A session stalled on an API error whose send was refused or did not land: clear the input box, or free the pane, then revive the pair again.
  - A session that ended its turn unfinished or waits on input: answer it, or tell it to carry on, with `lym creel post`.
  - A session with a question open in its pane: answer it there.
- `internal/tendercli/stopped.go`: after a revive, each such session is mailed to the orch above its run as a `[tender notice]` line with the reason and the way out.
  The report's `parent_told` says whether the mail was posted, and `not_told` why not.
  Both the `revive` verb and `ReviveStalled`, the dobby's automatic revive, go this way.
- The orch role lists the new notice, and the verb's help, the package docs and `docs/overview.md` describe the behaviour.
- `docs/research/area-trial-sandboxes-round-3.md`, which reported the problem, and its index entry name this change in their outcome; the study stays open.

## Design decisions

- The existing lists (`skipped`, `refused`, `not_landed`) keep their content; `stopped` repeats the sessions of them that need someone to act.
- Busy and finished sessions, orchs, and sessions a live pause entry covers are not listed as stopped: nothing is stuck there, or a resume gives them their line.
- A session whose state cannot be read stays under `refused` only, since a stop is not established.
- The engine only computes the stops; the CLI package sends the mail.
  A failed mail is logged and reported, and never fails the revive.
- The mail carries a topic per strand, so a later revive's notice replaces an unread earlier one, and the run's slug, so teardown drops it unread.
- When the dobby's automatic revive is refused, the orch can get this notice as well as the dobby's own API-error notice; this one adds the reason and the way out.

## Tests

`TestRevive` covers which sessions are listed, their reasons and ways out.
`TestTellParents_MailsTheOrchAboveTheRun` covers the mail over a real hub and an in-process creel daemon, and the report when no orch is recorded.
No revive against a live stuck session was run.

## Merge danger

**Door:** two-way
**Blast radius:** tender
