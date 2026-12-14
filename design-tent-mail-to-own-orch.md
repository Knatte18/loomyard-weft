# Carry a tented agent mail to its own hub orch, which runs unconfined

`tent-mail-to-own-orch` · Task · bug, creel, shuttle · running · Code-Burler-Review

## What was seen

Since 38da69d6a a tented launch or revival in the prime is refused, so a hub's orch runs unconfined while `shuttle.tenting` is on
(operator, 2026-12-14: the orch and every other prime session run outside tenter).
creel carries no mail from a tented sender to an untented strand (`internal/creelengine/doc.go`):
in one hub a post, reply, inject or forward is refused, and an orch counts as tented only by its orch state's run.
So with tenting on, a tented run agent cannot post a question to, or reply to, its own hub's orch.

## Idea

Let creel carry a tented sender's mail to an orch of its own hub, which runs unconfined in the prime by design,
while mail from a tented sender to any other untented strand of the hub, and to another hub's or machine's untented receiver, stays refused.
