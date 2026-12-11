---
round: 2
focus:
  - "In internal/shuttleengine/tenter.go (revivalLine), launchStrandLocked in internal/reedengine/spawn.go and stageLaunchScript in internal/reedengine/panebin.go, which types the composed line into the pane with send-keys when the launch script write fails: can any bytes of a session-editable stored cmd or resumeCmd, control characters included, run outside tenter, and does any legitimate engine line carry a character that the revival step refuses or alters?"
  - "For a tented orch strand whose stored line carries --remote-control, with orchengine.RevivalFilter (internal/orchengine/revival.go) applied and orch.remote_control off: does the replayed line parse and revive, in each of the wirings in internal/reedcli/cli.go, internal/areacli/inside.go and internal/battencli/wire.go, and do the filter, tenting.Unwrap and the new wrap compose correctly in every branch?"
  - "Which strands run inside tenter after a revival that a fresh launch ran outside it (status strand, runs strand, plain shells, the marker write and lym reed remove --detach of an opened session in internal/shuttleengine/open.go): does the change description match how long they stay so, given statuspane.StrandCurrent in internal/statuspane/build.go, and do those end steps still take effect inside tenter, including a write to the marker path under the anchor's .lym?"
  - "For a stored line that starts no program (empty, or a lone exit): what does a revival do when the tenter start check refuses, and what happens to the strands Resume would launch after it?"
  - "Does any test fail if Resume or the AddStrandUnless relaunch replays the raw stored line, or if one of the callers in internal/reedcli, internal/areacli or internal/battencli stops installing the revival wrap?"
---
