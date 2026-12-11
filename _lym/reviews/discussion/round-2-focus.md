---
round: 2
exclude_lenses: []
focus:
  - "Decision record D2-D4: for every input the broker acts on when it ends or relaunches a strand, which can a tented session write? Check reed.json's paneId and cmd against killStrandPanes (internal/reedengine/strand.go) and RelaunchStrand (hold.go), and settle whether the act can reach a pane the caller did not start."
  - "D2's identity record: what keys it, what shows it still names the live process after reed clears a pane binding (hold, reconcile, conflict repair, rebirth) or a tmux server is reborn, across the hubs sharing one per-user directory, and which check on this tree stops a tent writing it (guardedPaths in internal/shuttleengine/tenter.go)?"
  - "D3 and D5's start and relaunch: which fields of shuttleengine.Spec (internal/shuttleengine/spec.go) may a request carry and what bounds each, how does the prompt reach the host runner, what does the runner write under the target's .lym, and can any brokered launch or replay run untented (RevivalWrap, launchWithTenter when no tenter is on PATH)?"
  - "D5 and Scope: is every existing run flow either served or refused? Check gated starts (StartGated in webster, loom, seat, weaver, sheddriver; GateSpec and Spec.HoldDeferral hold Go values) and the re-join entry points Attach, AttachIfLive, AttachGated and ProbeGated."
  - "D7: does the socket check cover every route from a tent into reed's server and creel's socket (a connect grant on the existing socket file, a write grant on a socket directory that allows remove and rebind, a server under another TMUX_TMPDIR), does it work where the confinement is resolved inside a tent (lym gate test, hubgeom.CodeRunConfiner callers), and is each tool fact it rests on pinned, including which program connects from inside the tent?"
  - "D1, D3, D4, D8 and the acceptance criteria: check that the end scope of a task strand and of an orch agree across Decisions, that the record that gives an orch reach over a run is bounded, that the old-binary daemon, in-tent daemon and switch-off cases are stated correctly, and that the criteria reach each relaunch kind, the refusal inside a tent and the join by run id with broad tests."
---
