---
format: 5
approved: false
language: go
---

# Plan: Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on

Creel's daemon gains the strand broker: four verbs on its socket that place a tented caller by its kernel credentials and its pane's identity record, check the request against the caller's scope, and end strands or hand starts and relaunches to a detached host runner.
Reed spares and restores the panes identity records bind, and ends and relaunches on the record's pane; shuttle refuses an untented brokered launch; the prime dobby restarts creel's daemon while tenting is on.
The tented verbs that call the broker, their retry and their join, are a later part and outside this plan.

## Card Index

1 — reed-record-bound-panes — reed's reconcile spares and its resume restores the panes live identity records bind
2 — reed-record-pane-ops — reed's end and relaunch take the pane from the identity record, and the server listing answers pane pids
3 — shuttle-broker-entries — shuttle refuses an untented launch or revival on request and exports the account relaunch
4 — creel-broker-verbs — creel's protocol carries the four broker verbs to a seam with the caller's peer
5 — webster-run-deps — webstercli exports the run deps of a worktree for the host runner
6 — strandbroker-rules — the broker's pure rules of placement, scope and start spec, and its run directory files
7 — strandbroker-handler — the broker's handler places callers, ends strands and spawns registered host runners
8 — loom-broker-runner — the hidden `lym loom broker-run` verb holds a brokered run and records its result
9 — creel-daemon-broker — creel's daemon mounts the broker, and the run files D9's note
10 — dobby-creel-restart — each prime dobby tick starts creel's daemon while tenting is on

## Shared Decisions

- **Identity records as landed.**
  strand-identity-tent-check files the records one directory per anchor (`<anchor hash>/<guid>`), not per socket key as D2's text says.
  The scan (card 1) therefore reads every anchor's directory and keeps the records whose `Socket` is the server's socket path, which is the same set D2's scan under the socket key names.
- **The request belongs to strandbroker.**
  creelengine carries the broker's request and answer as opaque JSON (card 4), so it learns nothing of shuttle's spec or reed's records and keeps its import scan as it is.
  strandbroker declares the request, the spec with its refused fields, and the answer (card 6).
- **Pure core, thin shell.**
  Every rule of D2 to D5 is decided by `strandbroker.Decide` and `Place` over the package's own types (card 6), whose tier0 table is the acceptance criterion's broad test.
  The handler (card 7) gathers facts and carries out the action; its effects need tmux, a detached process and a peer in a pane, so it adds no test, and reed's record-pane end (card 2) and the runner's result (card 8) carry their own.
- **The record's pane, handed to reed.**
  The broker's end and the runner's relaunch set reed's record-pane mode on the target engine (card 2), so every kill and replaced pane on that engine comes from the identity record's live binding, read under reed's op lock, never from reed.json.
- **Every relaunch kind targets a held or unbound strand.**
  D3 targets a `relaunch` at a record with no binding, for each of its kinds.
  `resumeParkedDriver` (`internal/loomcli/driverresume.go:103`) types loom's resume line into a live driver pane, so a `loom-resume` first replays the held driver strand through reed's `ReplayHeldStrand` (card 2) and then types the resume line into the pane the replay bound (card 8).
- **`account` is shuttle's account move.**
  D5 names the kind's code, shuttleengine's account move (`accountrelaunch.go`), which relaunches under the account the hub's mapping resolves (`relaunchUnderAccount`); the request names no account and the broker writes no account setting.
- **No tenter found.**
  `tenting.Look()` answers the running lym binary, which runs tenter as a verb, so it finds none only off Linux or when that binary's path does not resolve (`internal/tenting/tenting.go:299-317`).
  The refusals of cards 3, 6 and 8 name that cause, its fix with a restart of creel's daemon from a host shell, or turning `shuttle.tenting` off, in place of the PATH install D3's way forward names.
- **D8 and reed's record reads.**
  Card 1's spare and restore act only where the records and reed.json disagree, which no session reed starts outside a tent leaves, so the in-process reed path of a verb with `LYM_TENTED` unset acts as before.
- **The starter reaches reed through the runner's environment.**
  The runner runs with `LYM_STRAND_NAME` set to the caller's name, so reed records the caller as starter of every strand the runner adds; no caller value reaches the runner's argv.
- **The answer at once.**
  A start or relaunch answers the broker run id and the target's shuttle run directory under its `.lym`, the root shuttle creates the run's own directory in.
  Shuttle creates that own directory inside the runner, after the answer (`internal/shuttleengine/rundir.go:245`), so the runner records it in its result, which `list` carries.
- **`PATTERN-lym-files` departure.**
  Cards 6 and 7 place the broker run directory under the per-user state directory and carry the `Pattern-Departure:` trailer the decision record's constraint names.
- **The dobby test's closures.**
  `TestEnsureCreelWhileTenting` (card 10) passes a switch reader and a counting start, as `TestRestartHubPushers` passes `startPusher`; a real start spawns a daemon, which tier0 forbids.
- **D9's note** is filed by card 9's run in the `closed-area` project, as a note.
- **tier0 budget.**
  The cards' tier0 estimates sum to about 1.6 s: card 1 0.1, card 2 0.3, card 3 0.2, card 4 0.3, card 6 0.1, card 8 0.5, card 10 0.1.
  Card 8's second test is tier1.
