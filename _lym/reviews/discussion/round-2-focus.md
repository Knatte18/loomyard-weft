---
round: 2
exclude_lenses: []
focus:
  - "Waits (D3, D7): for each way an action's or a front task's depends_on or holds can come to be met or stuck (a member of an open beam that landed only into the beam, a prune that strips a done entry, an entry moved under a beam after the write, an open front task that waits on the action directly or through a held task), does the action start only when the awaited code is in the prime, and can every wait still end? Check against metBelow in internal/boardengine/dependency.go, Store.Prune and openFront in internal/dobbyengine/starts.go."
  - "Runner steps (D4): after the waits for the land lock and the parent lock, which start conditions, commands and settings are read again, and what outcome does each change during the wait give? Does every wait, including the one for a re-exec in D5, have an end that someone can see?"
  - "State changes (D5, D6, D9, D10): for each status of an action, trace a stop, an edit by an orch, a board rewrite of depends_on or holds (prune, removal, merge, rename), a later release and a second machine. Does each case have exactly one outcome, and can a script run twice or a stopped run be recorded as a success?"
  - "Process ends (D4, D5, D10): are the claims on what ends the runner, the shell and the script's processes true on Linux and on Windows, with a live leader and with a dead one, and where no scope starts? Check internal/runproc/end.go, internal/verifyrun/tie_linux.go and tie_other.go, proc.KillTree, proc.HoldNamedJob and proc.TerminateNamedJob, and internal/dobbyengine/scope.go."
  - "Attack surface (D2, D6): through which paths can an agent write the action config or obtain a release, counting --set, --unset, the editor, a reconcile and a lym call made by a running script that carries no strand name, and does the record state the bound of each? Check refuseAgentTrustedLoginsWrite and refuseHubWrite in internal/configcli."
  - "Locks and the prime (D4, Constraints): which other holders or waiters of the parent lock and the land lock, including the pusher's parent reset in internal/runpusher and a lym verb the script itself calls, meet the runner, and which states of the prime's tree pass the runner's steps yet fail tools/deploy/main.go?"
---

All lenses stay in the fan.
The next review reads text that changes the start conditions, the state changes, the process ends and the operator bound, and no fresh reviewer has seen that text.
