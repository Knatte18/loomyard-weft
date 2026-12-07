---
round: 2
focus:
  - "In internal/orchcli/remotecontrol.go (turnOnRemoteControlForStrand, wireOtherHub, remoteControlClient), which callers may act on another hub's strand, and does that hold to PATTERN-agent-addressing's cross-hub rule, including creel.trusted_hubs and exact orch names?"
  - "In internal/orchcli/remotecontrol.go#callerStrand, is the calling strand identified correctly when the verb runs from a worktree of another hub, both for the permission check and for deciding that a request names the caller itself?"
  - "In internal/orchcli/remotecontrol.go, does the access the verb grants match the board entry, which opens it to the strand itself and to an orch, including for a process in no strand's pane, and do the rc-on Long text and internal/orchcli/doc.go describe that access?"
  - "In internal/orchcli/remotecontrol.go#queueRemoteControl, what happens on a second call before the pane carries the RC mark, and what does a strand naming itself learn about whether its session connected?"
---
