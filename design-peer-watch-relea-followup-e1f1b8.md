# Farm-user server follows the operator's verified release

`peer-watch-relea-followup-e1f1b8` · Task · enhancement, farm, deploy · draft

Depends on: [`peer-watch-release-docs`](design-peer-watch-release-docs.md), [`farm-own-boundary`](design-farm-own-boundary.md)

In farm-user mode the farm server at /var/lib/lymfarm/lym starts no followInstalled loop (internal/farmserve/serve.go serveStored runs it only when opts.OwnUser != nil). A deploy on a farm-user serving machine therefore reaches a machine that only sends runs to it only after a caller pushes a newer release or the peer setup script runs again. Closing this needs a verified-release directory that the farm user can read, which tools/deploy and the operator's state directory do not provide today, and a design for how the farm user's server follows it under PATTERN-lym-release. The peer-watch-release-docs run accepted the gap (review finding F3) because its record adds no release channel.

The arbiter of run peer-watch-release-docs left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the gap. A farm user's server takes a new lym only from a caller's push or the next run of the peer setup script, as docs/gate-farm.md states. A farm-user server that follows the operator's verified release is left to a later task.
