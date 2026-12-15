# Tell the orchestrator when its `defer` of a context cycle is refused

A `defer` reply to the note request of a hard or requested context cycle was only logged by the watcher.
The orchestrator's post had succeeded, so it believed the cycle was deferred until the note phase timed out.

The watcher now answers such a reply with a mail.
It says that the `defer` was refused and names the note file and its template again.
A `defer` of a soft cycle still declines it, as before.

## How the refusal fits the note phase

- **Posting.** Reading the reply records a refusal as owed in the persisted state, and the note phase posts it.
  It goes through the same persisted step as the note request,
  so a restart or a failed call neither loses it nor posts it twice.
- **Note gate.** The refusal starts or continues a turn.
  Once the orchestrator has read it, the gate passes only on a turn end in a later second than the read.
  A turn end that handed the mail out and continued the turn so never lets a half-written note through.
- **`/clear` and `/compact`.** A refusal still unread when the gate passes is withdrawn first,
  so it never reaches the cleared or compacted session.
  A withdraw that fails holds the gate until a later poll succeeds.
- **Timeout.** The note phase still times out counted from the read of the first note request.
  Repeated defers are each refused, and they cannot extend the phase.

## Design decisions

- The refusal takes the note request's place as the message a reply answers, so a `defer` of the refusal is refused too.
- A `defer` that arrives after the note is written gets no refusal in any cycle, since the cycle goes on at the turn's end.
- The refusal's text is a new stencil, `orch-template-defer-refused`, and the orchestrator's role text says that only a soft request can be declined.
- Reply handling moved from `internal/orchengine/watcher.go` to `internal/orchengine/watcher_replies.go`,
  since `watcher.go` is over the file-length cap and may only shrink.

The tests drive a refused `defer` through both cycle modes, with the refusal read and unread,
and through a failed post, a post whose answer was lost, an unacknowledged read and a repeated `defer`.

## Merge danger

**Door:** two-way
**Blast radius:** orch
