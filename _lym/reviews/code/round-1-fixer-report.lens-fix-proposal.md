```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F3, F4, F5, F6, F7).

**LOW — F3, `internal/beamcli/dobbyagents.go` `Idle: probe.Idle || probe.Draft`**
- **Summary:** Draft text that is not the prompt line now counts as idle, so an agent can be restarted while someone types in its pane.
- **Case:** Nobody has submitted the line, and an operator attaches to the pane and types text into the input box. The reading is untaken, held and `Draft` set. The grace runs for two minutes. The agent is then ended and its notes are re-queued.
- **Evidence:** `session.go:417` and `readiness.go:164-165` set `Draft` from any non-empty box text, not only the prompt line. The review's own `fix` flags this as unverified, since `IdleProbe` carries no draft text.
- **Why it is only LOW:** The restart is capped at two. A taken line is checked first and never restarts. The case needs an operator typing in an agent pane during the first minutes.

I found no breakage in the other proposals:
- **F4:** the `stepFailed(nil)` recovery after a successful removal matches `settleTriageAgent` and `postTriageHandOn`.
- **F6:** `triageCapLoggedStrand` is never reset, but the restart changes the strand GUID, so the line logs again for each new strand.
- **F1:** `strand-3` in the test follows from the sequence of starts. The first start is `strand-1` and the restart makes `strand-2`. The interrupted restart then starts `strand-3`, which the final restart stops.
- **F5 and F7:** doc and comment text only.

Tool calls:
1. `grep -n Draft` in `readiness.go` and `session.go`. My context did not show where `Draft` is set.
2. `sed -n 395,422p` in `session.go`, plus `grep -n draft` in `readiness.go`. My context lacked the probe branches.

No throwaway repositories created.
