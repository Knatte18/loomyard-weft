---
round: 1
focus:
  - "Descriptor lifetime across the exec (handover_unix.go, run.go beforeExec and execFailed): settle whether the duplicated, inheritable descriptor can reach any process other than the replacement, including a child started concurrently by another goroutine, and whether every path after the dup closes it."
  - "Takeover in the new process (viewcli/cli.go serveOptions, handover.go InheritListener): settle what happens to the inherited socket when the variable is stale, malformed or names an unrelated descriptor, and when Run returns before or without serving on Options.Inherited (lock, state or option errors, an already running server)."
  - "Inherited listener against port and mode selection (run.go listenForMode, startingState): settle whether skipping listenLoopback keeps the recorded port, DevPort and dev-mode exclusion rules correct for every combination of previous state and DevDir."
  - "Options.Listen now states that the listener implements syscall.Conn and keepAcrossExec asserts it unchecked: settle whether every Listen implementation in the repository, test ones included, satisfies it on every path that reaches beforeExec."
  - "Rewritten run_test.go subtest: settle whether it still checks everything the old one did (failed exec, kept identity, lock state, environment), whether it fails without the fix, whether it builds and passes under the Windows branch, and whether newHeldPorts and comments that speak of the port gap are still accurate."
  - "Scope against the goal: settle whether the built-binary check in internal/viewcli (TestViewHalts_HeaderSwitchesAndInboxActionsAct) and every other place that relied on or described the close-then-relisten behaviour is consistent with the handover, docs/hub-view.md and doc.go included, Windows among the cases they describe."
---

The diff is one commit over eight files. The decision record holds only a Goal section, so scope is measured against its "What was seen" and "Idea" text.
