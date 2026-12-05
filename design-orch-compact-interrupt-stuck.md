# An interrupted compact leaves the orch watcher stuck in compacting

`orch-compact-interrupt-stuck` · Task · bug, orch · running · Code-Burler-Review

## Seen (2026-12-05, the prime's orch on Neve)

The watcher started a compact cycle on the hard threshold, and the orch wrote its note.
The operator then interrupted the `/compact` in the pane.
`lym orch status` kept `phase: compacting` with `stuck` empty, and a `lym orch refresh` request made after it sat queued as `cycle_request` behind that phase.
No `lym orch` verb moves a cycle out of a phase whose compact will never finish: `withdraw` removes only the pending request, and `stop` resumes the same session at the next start.

## Idea

The watcher notices a compact that ended without completing, such as an interrupted `/compact`, and leaves the `compacting` phase:
it marks the cycle aborted, names the reason in `last_abort_reason`, and takes the next pending request, so a queued refresh then runs.
A compact that has not finished within the handoff timeout counts the same way.
Show it with a watcher test that an interrupted compact followed by a clear request ends in a clear.
