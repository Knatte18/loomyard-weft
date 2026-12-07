---
round: 1
focus:
  - "Caller identity in `callerStrand` and `turnOnRemoteControlForStrand` (internal/orchcli/remotecontrol.go): it lists the strands of the hub resolved from the working directory only. Settle what a non-orch strand is judged as when it runs the verb from a directory of another hub, and whether the 'itself or an orch' limit holds there, on Linux and on the environment fallback."
  - "Cross-hub path (`wireOtherHub`, `hubOf`, `remoteControlClient`, `WaitInject`): trace a call from an orch pane of one hub into another hub's creel daemon. Settle whether that daemon accepts a program claim and the wait-inject from such a process, and whether config, reed server and daemon all belong to the target hub, including when the daemon or prime worktree is not up."
  - "The mark and the `connected` report (`queueRemoteControl`, `strandRemoteControl`, creel's remote-control delivery): settle whether delivery marks the pane of a non-orch strand in a worktree other than the daemon's, whether the mark is set before the outcome is recorded, and what each non-delivered outcome kind reports to the caller."
  - "Widened `Store.InjectCommand` (internal/creelengine/verbs.go): settle whether every layer behind it (request handling, sender identity, delivery, expiry, wait-inject authorization) is sound for a non-orch receiver and a strand sender, including a strand that signs its own command."
  - "Self request while the caller's turn is still running, and repeated calls before the mark is set: settle whether the command can be typed into a session that is already connected or connecting, and what that does."
  - "`rc-on` flag modes: settle that the RC click command line reed draws still passes the new flag-group rules, and that making the verb operator-audience satisfies the repository's CLI and help-text constraints and the docs they name."
---

Seed pass: the entries come from reading the non-test diff against the board entry.
None has been verified, and the ordinary diff review applies in full besides them.
