# Report each session a revive leaves stopped, and tell the orch

`lym tender revive` leaves a session alone when a draft or another hold is on its pane,
and when the session is not stalled on an API error.
That guard stays as it is, but the skip was easy to miss, so a session could stay stopped with no one knowing.
Revive now names each such session that stands stopped, with a way out, and mails the orch above its run.
It types nothing new into any pane.

- The revive report has a new `stopped` list.
  Each entry holds the strand, slug, reason, way out, `parent_told`, and `not_told` when the mail was not posted.
- The orch gets a `[tender notice]` mail per stopped session, and the orch role says how to handle it.
  A failed mail is logged and reported, and fails no revive.
- The dobby's automatic revive sends the same mail, at the first sight of an API-error episode too.

## Design decisions

- What counts as stopped:
  - A session stalled on an API error whose line did not land or was refused.
    The way out is to clear the input box, close the menu, or wait for or clear the named cause, then revive again.
  - A session that is asking.
    A question it mailed is answered with `lym creel post --reply`; anything else the operator answers in its pane.
  - A session that ended its turn unfinished (idle-stalled, not on an API error).
    The way out is `lym creel post <strand>`.
- Not listed: busy and finished sessions, orchs, and sessions a live pause entry covers.
  Also sessions with no turn since start or clear, dead ones and unsettled ones; these stay under `skipped`.
- The mail goes to the orch the session's agents reach as their parent (`orchcli.NotifyAskerHalt`).
  A beam's held orch that reads down therefore still receives it.
- The mail's topic is per strand, so a later notice replaces an unread earlier one.
- The mail carries only the reason's first line, which drops the quoted pane tail.
- `revivePending` now counts only injects (`LogEntry.RecordsInject`).
  Otherwise a mailed notice would read as a pending revive inject and block that orch's later revives.
  A revert does not undo this for notices already mailed:
  the old count reads them as pending for as long as creel's log holds them, hence the one-way door below.
- The notice's hub-backed checks run inside `TestPauseAndResume_WriteLiftAndRefuseOverTheHub`,
  over the hub that test already builds, so `internal/tendercli`'s tests build no extra hub for them.

## To check by hand

- A session waiting on the operator may be handed to the orch.
  An idle-stalled session that is in fact waiting on the operator gets the way out
  to answer it or tell it to carry on with `lym creel post`, with no mention of the operator.
  See `stateWayOut` in `internal/tenderengine/stopped.go`.
- The stopped notice must not skip a beam's orch that is held but reads down.
  The route for this is `NotifyAskerHalt` in `internal/orchcli/notify.go`, called by `tellParent` in
  `internal/tendercli/stopped.go`; confirm it on a live hub.
- The way out for a refused send must fit its cause.
  `sendStop` in `internal/tenderengine/stopped.go` picks among clearing the input box, closing a menu,
  and waiting for or clearing the named cause; confirm each against a real refusal.
- When a send fails because the input box holds other text, the reason's first line quotes that text,
  so the mail to the orch carries it.
  See `confirmPasted` in `internal/shuttleengine/send.go`.

## Merge danger

**Door:** one-way
**Blast radius:** tender
