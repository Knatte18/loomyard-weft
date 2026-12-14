---
round: 2
exclude_lenses: []
focus:
  - "D1, D2 and D9 in `_lym/discussion/decision-record.md`, access to `lym view`'s action table: who can run an action or a board write, counting an untented same-user run agent that can read the state file's token and set its own `Origin` and `Host` headers, and a tented session that may or may not reach 127.0.0.1 through the tent's proxy. Does each stated bound match what the code admits (`internal/loomcli/decisioncmd.go`, `parentreview.go`), and is any remaining gap stated where the parent will see it?"
  - "D15 (`lym view serve --dev` and `open --dev`): what a writer of the dev directory can do, what bounds it, who may pass the flag, what happens when a server of the other mode already runs, which layouts win over each hub's `view.layouts`, and whether a re-exec keeps the mode."
  - "D1's server lifecycle against D9's child verbs: re-exec and idle exit while a child runs, what holds the lock and port across the exec, reaping (PATTERN-child-processes), what a hub teardown does to a child acting in that hub, and how a hub path handed by `open` (D3) reaches the server, is checked and persists."
  - "D2's `/auth` redirect cookie and D9 and D12's refusal and 409 display: is each browser and htmx 2 behaviour they rest on stated with its observed result and source, and does the design work under that behaviour?"
  - "D8, D9 and D10 write paths, checked against the code: does each switch write what its readers actually read (`beam.gate_host` is looked up per task in `internal/dobbyengine/tasksetting.go`, the gate route in `internal/gatecli/farmroute.go` reads `gate.farm.enabled`), does the named verb accept the write from where the view runs it, and under which lock?"
  - "Data sources read from another hub, not yet traced: do the A4 dobby notices (`Notice`, `Noticed` in `internal/dobbyengine/state.go`), the A6 sessions asking (`SessionAsking` in `internal/shuttleengine/sessionstate.go`) and the account windows H4 shows each have a reader that works from another hub's geometry?"
---

No lens is excluded: the fixes to the access, dev-mode and write-path decisions will add design text that no reviewer has read.
