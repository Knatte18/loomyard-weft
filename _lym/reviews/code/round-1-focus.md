---
round: 1
focus:
  - "`liveHolder` in `claudeengine/resume.go`: settle what happens when `proc.PIDInNamespace` answers false for a reason other than a gone process or namespace (unreadable `/proc/<pid>/ns/pid` link, unreadable status, failed `/proc` read, reader inside a confinement). Such an entry holds nothing, so check this against the two-processes-never-drive-one-session invariant the function's comment states, and who can be the reader in each case (hub, orch, a tented strand)."
  - "Namespace matching: settle whether the pid-namespace inode taken from `pidDomain` can name the wrong process or none (namespace inode reuse with a leftover entry, the machine-id part of `pidDomain` being ignored, a `pidDomain` that does not have the `:pid:[` form, an empty own namespace, Windows), and whether the start-time comparison is valid for a translated pid."
  - "The Bound in `claudeengine/doc.go` and the comments on `PIDInNamespace` and `SessionHolder`/`CheckResume`: verify each claim against the code, including which processes a reader can actually see and read, and whether any nearby text on the session prober or on the holder lookup is now stale."
  - "Scope: walk every consumer of the pid that `SessionHolder` and `SessionHeldError.PID` now return (`relaunch.go`, `stepstop.go`, `run.go`, `orchcli/start.go` and whatever they hand it to) and every other reader of a registry pid (`registryHoldsLiveEntry`, `prober.go`); settle whether each is correct with a translated pid, or needed the same change and did not get it."
  - "`resume_linux_test.go`: settle whether each case would fail if the behaviour it names were broken (notably the gone-namespace and earlier-process cases), whether the skip on a refused user namespace can leave the fix unexercised, and whether the tier it requires and its cost follow the repository's test rules."
---

Seed pass: the diff is one commit (six files) and the decision record holds only the Goal, with no plan. Scope is measured against that Goal and the commit's `Root-Cause` line.
