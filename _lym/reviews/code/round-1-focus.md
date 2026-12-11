---
round: 1
focus:
  - "internal/parentlock/store.go ProcessAlive: does swapping proc.IsAlive for proc.IsRunning settle the zombie case for every caller that judges a record through ProcessAlive (lock holder, queue ticket, landing-queue entry, gate mark leader, pause and move records), and does any caller depend on a zombie still reading as live?"
  - "Decision record Goal, Windows paragraph: the Goal says proc.StartTime returns an empty start time on Windows so a recycled pid reads as the dead holder; check whether the one-line fix is the full scope the key asks for, or whether the Windows recycled-pid case is left unaddressed without a recorded ruling or departure in the commit message."
  - "internal/parentlock/processalive_linux_test.go: does the Waitid WEXITED|WNOWAIT loop reliably leave the holder a zombie before the second assertion, can t.Parallel with a child the test reaps itself race anything else in the package, and is tiergate.Require(t, 1) the right tier for a test that spawns a process?"
  - "Test economy: internal/proc/proc_linux_test.go TestIsRunning already pins that a killed, unreaped child reads as not running; settle whether the new parentlock test adds a distinct check (the ProcessAlive wiring and start-time path) or duplicates it."
  - "Comment and doc wording in internal/parentlock/doc.go and the ProcessAlive doc comment: do they follow the repository's comment conventions and state the zombie rule accurately, and does the commit message's Root-Cause trailer match the defect the Goal names?"
---

The diff is one commit (48f5db7d1) touching store.go, doc.go and a new Linux test.
Other liveness call sites that use proc.IsAlive directly (gateslot/wait.go, gatecli/detachfront.go, adoptcli/deps.go, reedengine/lifecycle.go, logger/retention.go, loomcli/start.go) are outside the diff and outside the Goal's one-line fix; they are not focus entries.
