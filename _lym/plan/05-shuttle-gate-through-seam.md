# Card 5 — Shuttle's verbs and the gate fixer take reed through the seam

**Create:**
- `plan:internal/shuttlecli#shuttleCLI.joinCmd` -> `func (c *shuttleCLI) joinCmd() *cobra.Command`

**Edit:**
- `internal/shuttlecli#Command`
- `internal/gatecli#strandRig`
- `internal/gatecli#newStrandRig`
- `internal/gatecli#newCardFixer`

**Extends:**
- `internal/gatecli/doc.go`

**Uses:**
- `plan:internal/shuttleengines#Access`
- `plan:internal/shuttleengines#AccessSpec`
- `plan:internal/shuttleengines#Reed`
- `plan:internal/creelcli#BrokerDial`
- `internal/shuttlecli#strandResolver`
- `internal/shuttlecli#shuttleCLI.awaitForksCmd`
- `internal/gatecli#newFixerStopper`
- `internal/gatefixer#Registrar`
- `internal/gatecli#TestNewStrandRig_RunnerIsWired`
- `internal/shuttlecli#TestAwaitForksVerb`

**After:**
- `2-shuttle-brokered-runner`
- `3-strandbroker-client`
- `4-reed-access-seam`

**Intent:**
D6 for `lym shuttle` and `lym gate test`'s fixer handoff: both build reed and the runner inline today (shuttlecli/cli.go:136-144, gatecli/cardfixer.go:142-143) and now take them from `shuttleengines.Access`, with `creelcli.BrokerDial(location)` as the dial.

`Command`'s persistent pre-run builds an `AccessSpec` from the reed and shuttle configs, the reed geometry, the location's config `Dirs` and `hubgeom.EngineWorktree`, and sets `c.runner` to the access's runner, `c.engines` to its engine set and `c.reed` to its `Reed`, which satisfies `strandResolver`.
Inside a tent `run`, `agent` and `open` then reach the broker through the brokered runner's `Run`, `StartSession` and `Open` (card 2), and `await-forks`'s one reed call, `ResolveStrandGUID`, is answered from `list`; `AwaitForks` reads the run record and the provider's transcript, never reed, so it runs unchanged.
`SetPause` and the other setters run on the access's runner as today.

`joinCmd` is the new verb `lym shuttle join <run-id>`, which `Command` registers beside `run`: D5's join by id, the way forward every brokered join past its cap names (card 2).
It calls the runner's `JoinRun` with the id and prints the recorded result as one envelope: the outcome, the gate verdict when the run had one, the shuttle run directory, the kind's answer bytes, and the recorded error with its way forward, exiting 0 for a done outcome with no error and 1 otherwise.
A join past the cap again prints the id and exits 1, so calling it again keeps joining.
On a runner that is not brokered it refuses naming that only a tented caller's brokered runs carry an id and that a host shell waits on a run with `lym shuttle run` itself; the input is `lym shuttle join` from a host shell.
What it lets through: a read of a run's recorded result, only for a run the caller's own `list` shows, which the broker scopes (D4); it starts, ends and types nothing.
`newStrandRig` builds through the same seam; `strandRig.reed` becomes a `shuttleengines.Reed`, which the gate fixer's `Reed` (`shuttleengine.ReedOps`) and `Registrar` take as before.
Inside a tent the fixer's start is an ungated broker start (card 2), its stop a broker `end`, and its liveness reads `list` through the brokered `Reed`.
`newCardFixer` hands `Registrar` an empty owner inside a tent, so no runproc registration of a pane pid is attempted:
the broker registers the host runner under the run's slug itself (D5), and the listing carries no pane pid to register.
`detachfixer.go` needs no change, since it reaches reed only through the kit.

D8: outside a tent the seam answers `reedengine.New` and `shuttleengine.NewRunner` over the same inputs as the inline code, so `TestNewStrandRig_RunnerIsWired`, `TestAwaitForksVerb` and every shuttlecli test pass unchanged.
The brokered branches these verbs now reach are held by card 2's and card 4's tests, and the plan's tmux-tier test drives `lym shuttle run` and `lym shuttle join` from a tented pane, so this card adds no test.

`gatecli`'s `doc.go` names the seam the fixer rig is built through and the empty owner inside a tent.

**ImpactSummary:** two wiring sites now call the seam; strandRig's reed field widens to an interface its only readers already take; shuttle gains the `join` verb, which serves only brokered runs; outside a tent the built values are the same, so no existing verb changes.
