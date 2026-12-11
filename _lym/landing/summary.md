# Send Slack only knock-offs, reminders and replies; tie answers to items

At orch autonomy `halts` and `full`, Slack now carries only what needs the operator:
knock-offs, the dobby's reminders of those about runs it lists, and the orch's replies to the operator's own Slack messages.
A thread answer in Slack now reaches the orch tied to the knock-off or reminder line it answers.

## What changes

- **Turn-end hook (`internal/slackcli`).**
  It no longer posts a reply because it opens with `[operator]`.
  At `halts` and `full` it posts a turn's final text only when creel's log holds a `read` event by the orch strand
  of a `<shortname>:SLACK` message whose subject does not open with the relay notice prefix, since the last recorded turn end.
  It records every turn end's time in a file per orch strand in the relay's state directory (`slackengine.TurnEndPath`).
  A hook with no recorded turn end reads the current time as the last one, so its first turn end posts nothing.
  The hook posts the reply marked as the hook's reply.
  At `off` it still posts every reply while the presence is slack.
  The `slack-operator-only` row's text in `internal/stopclass/actions.go` and `docs/overview.md` changes to match.
- **Relay (`internal/slackengine/outbound.go`).**
  At `halts` and `full` the relay posts a message from an orch strand only when it opens with a knock-off header or carries the reply mark.
  It handles any other such message unposted and mails the sender a `[slack relay]` notice naming the way forward.
  Messages from hub programs, such as the dobby's reminder lines, pass as before, and so do the relay's own notices and `[lym-bridge]` posts.
- **Reply mark (`internal/creelengine`).**
  `PostTags.TurnReply` and the request and message field `turn_reply` carry the mark.
  Only the Go client sets it, so `lym creel post` cannot.
  `slackengine.RelayNoticePrefix` is now exported for the hook.
- **One header parser (`internal/creelengine`).**
  `ParseKnockOffHeader` returns the kind phrase, slug and key over the four openers and the legacy `severe halt` opener.
  `creelengine.openingSlug`, `slackengine.knockOffHeader`, the digest in `internal/reportengine` and the dobby's creel-log scan call it.
  It drops a leading Slack mention and undoes Slack's escapes, so it reads a post as Slack holds it.
- **Thread answers (`internal/slackengine`).**
  `readThread` keeps the thread's first message as the parent.
  A reply under a knock-off post or a dobby reminder line is forwarded with that header or line quoted first, opening `> in reply to: `.
  Only the header line, or the reminder line, is quoted.
  The two reminder line formats move into one exported formatter and parser in `internal/slackengine`, which `internal/dobbyengine/waitreminder.go` formats through.
  `scanThreads` reads the threads of open knock-offs and their reminder lines past `threadRetention` until the knock-off ends;
  an ended knock-off's thread falls back to `threadRetention`.
  A `thread_broadcast` reply is still skipped in the thread read and reaches the orch as a top-level message.
- **Dobby records and reminders (`internal/dobbyengine`, `internal/beamcli`).**
  The dobby now records and reminds of a knock-off another sender posted to `<shortname>:SLACK` about a run it lists,
  the orch's own and every `held`, `split ready` and `merge ready` line included, keyed by header and ended at the event that settles it.
  It records only posts made after its first scan, and a run no longer listed ends its posts.
  A knock-off about an entry that is not a listed run, or posted before the first scan, is neither recorded nor reminded of.
  A knock-off the dobby posted itself is recorded once.
  The relay reads the open set through the `OpenKnockOffs` seam that `internal/beamcli/dobbycreel.go` and `dobbydeps.go` wire from the dobby's record.
- **Orch role and stencils (`contracts/orchrole`, `contracts/stencils/autonomy`).**
  They say a knock-off at `full` holds only its item and waits with no time-out, while every other run, entry and item goes on.
  This is role text only: the hold machinery is unchanged.
  The reminders the role text promises are the dobby's, within the limits above.
  They say the orch posts to the relay only knock-offs and that the relay refuses anything else.
  The "Reaching Slack" section no longer asks the orch to open its reply with a marker and asks it to end a turn that answers the operator with the answer.

## Design decisions

- The mark is a message field, not text, so an orch's own post cannot forge a reply.
- A reply follows only a forwarded operator message, never a relay notice.
  It posts the turn's final text once, which can hold status that the turn also handled.
- Claude Code's Stop hook does not run when the operator interrupts a turn.
  Such a turn posts nothing, its pending answer carries over, and the next turn's final text posts in its place.
- Mail handed over at a Stop is journaled after the recorded turn end,
  because the Slack hook runs before creel's Stop delivery in the merged Stop command.
  The end of the turn that mail continues therefore posts the answer.
- The hook and the relay read the autonomy level through `stopclass.Decide` with the level alone, as `internal/slackcli/wiring.go` does today.
- `cmd/lym/filelength_test.go` lowers the ratchet of `internal/beamcli/dobbydeps.go` and `internal/creelengine/verbs.go` to their new lengths.

## To check by hand

Nothing was run against a live Slack workspace.
Check at `full` with the presence at slack:

- an operator message answered mid-turn posts that turn's reply, and the next turn, started by other mail, posts nothing;
- an orch's status line posted to `<shortname>:SLACK` draws the `[slack relay]` notice;
- a thread reply under an `[operator] held` post older than a day still reaches the orch with the header quoted, until the hold ends.

## Merge danger

**Door:** two-way
**Blast radius:** slack
