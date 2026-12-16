# Restart a tenting hub's orch

`tented-orch-restart-refused` · Task · bug, orch, shuttle · draft

Depends on: [`tenter-check-timeout`](design-tenter-check-timeout.md)

With `shuttle.tenting` on, `lym beam start` in the prime after `lym beam stop --all` brings the dobby up but refuses the orch: a prime start under tenter is refused because the orch's git dir is the code store's common dir, and lym starts the orch under tenter while the switch is on. A hub with tenting on loses its orch at every restart.

Idea: start the orch unconfined, as the closed-area design runs it, or grant the prime's common git dir so a tented prime start passes; pin it with a test that restarts a tenting hub.

Found in the lyt trial, docs/research/area-trial-lyt-steps-4-7.md.