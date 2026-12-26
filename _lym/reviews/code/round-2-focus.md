---
round: 2
focus:
  - "In pattern/PATTERN-daemon-wakeups.md, Backoff bullet, check the list of waits that keep a fixed interval while they spawn against the code: is every such wait listed and is each stated bound as wide as what the wait spawns or captures? Include dobby's loop (internal/dobbyengine/loop.go and wake.go), shuttle's Wait with its pane captures (internal/shuttleengine/dialog.go and send.go) and the peer discovery loop's ssh spawns (lymnet/peerservice/discovery.go)."
  - "In pattern/PATTERN-reed-panes.md and the Display-only options section of internal/reedengine/doc.go, do the statements about which options a Go decision may read match every option Go code decides on?"
  - "In pattern/PATTERN-peer-join.md, section The WSL bound, do the rules match lymnet/peerservice/discovery.go on which address the service listens on and on which peers are dialled while the host status is stale, including the SSH dials in refresh and kicked? Do the comments in lymnet/peerservice/doc.go and on Discovery.Run agree?"
  - "In pattern/PATTERN-config-layers.md, do the stated cases of direct layer-file reads cover every such read, and does any such read hand on a value lym runs with? Include internal/configcli/configcli.go, internal/gateslot/config.go with internal/peercli/join.go, and all of internal/dobbyengine/reinterpret.go and internal/driftengine/askparentcarry.go."
---

The entries cover the places where round 1 found pattern text that claims more than the code bears out.
