# Tell the orch when its defer of a hard or requested cycle is refused

A `defer` reply to the note request of a hard or requested context cycle was only logged by `readReplies`.
`lym creel post --reply <id> defer` still answered `ok: true`, since a post confirms delivery alone.
The orch session so believed the cycle was deferred and waited until the handoff timed out.

Now the watcher mails the orch a refusal.
It says the `defer` was refused, names the note path and the note template, and asks the orch to write the note and end its turn.
A soft cycle is unchanged: `defer` still declines it while the note is unwritten.
A `defer` after the note is written is still ignored, since the cycle proceeds at the turn's end.
Part of #464.

## What changes

- `internal/orchengine/watcher_replies.go` is new and holds `readReplies`, moved out of `watcher.go` with the refusal logic added, so `watcher.go` shrinks and its length ratchet in `cmd/lym/filelength_test.go` drops to match.
- `readReplies` records an unwritten-note `defer` of a non-soft cycle as `State.DeferRefusal = owed`.
  `tickHandoff` posts the refusal through `postDeferRefusal` once the orch has read the note request, and marks it `sent`.
- The refusal text is the new stencil `orch-template-defer-refused`, rendered by `RenderDeferRefusal`.
  It is registered in `contracts/stencils`, and `contracts/orchrole/orch-role.md` tells the orch that such a `defer` is refused by mail and the note is still due.
- `Creel` gains `MailWithdrawn`, backed by a journal fold in `internal/orchcli/creelseam.go`, to tell whether a withdraw removed a mail.
- `doc.go` describes the new behaviour.

## Design decisions

- **The refusal takes the request's place.**
  `State.RequestID` follows the newest mail asking for the note, so a further `defer` answers the refusal and is refused again.
  `State.RequestReadAt` is not moved, so refusals never extend the handoff timeout.
- **The note gate waits for a turn end after the orch read the refusal.**
  Mail to an idle orch starts a new turn, and a turn end recorded before the read, in the same second included, does not count.
  Without this wait the gate could pass on the turn end that preceded the mail, and `/clear` or `/compact` would hit a turn the refusal had just started.
- **An unread refusal is withdrawn when the gate passes or the phase aborts** (question, timeout), so it never reaches a cleared or compacted session or an ended cycle.
  The withdraw is receiver-wide and can remove the resume line of a lifted pause; `State.ResumeLineWithdrawn` records that before any call that can fail, and the mark is cleared afterwards.
  A withdraw whose answer was lost counts as done when the journal shows the mail withdrawn.
- A failed refusal post is sent again on the next tick; a journaled post is adopted, not repeated; an unacknowledged reply is refused once.
- `DeferRefusal` is cleared by `toIdle` and `ResetForFreshLaunch`.

## Check by hand

- In `abortHandoff`, an abort of the note phase with a refusal outstanding reads the refusal's state through creel.
  A phase that aborts while that refusal has no recorded standing, or after its withdraw was lost across a restart, may leave a stale refusal for the next cycle.
  Check the abort path in `watcher_replies.go` for this.
- In `settleDeferRefusal` and `withdrawUnreadRefusal`, a withdraw whose answer is lost holds the gate until the journal shows the withdrawal.
  The new tests cover one lost answer; check that a journal read that keeps failing cannot hold the gate past the handoff timeout.
- Tests added in `watcher_replies_test.go`, `watcher_test.go` and `creelseam_test.go` were not run by hand here.

## Merge danger

**Door:** two-way
**Blast radius:** orch
