# Card 6 — Batten, burler and weaver take reed through the seam

**Edit:**
- `internal/battencli#battenCLI.primeShuttle`
- `internal/battencli#primeShuttleRunner`
- `internal/battencli#IntakeShuttle`
- `internal/battencli#ArbiterStrandLive`
- `internal/burlercli#burlerCLI.wireHub`
- `internal/burlercli#burlerCLI.runCmd`
- `internal/weavercli#resetDepsFor`

**Extends:**
- `internal/burlercli/doc.go`
- `internal/weavercli/doc.go`

**Uses:**
- `plan:internal/shuttleengines#Access`
- `plan:internal/shuttleengines#AccessSpec`
- `plan:internal/shuttleengine#NoBrokerRequest`
- `plan:internal/creelcli#BrokerDial`
- `internal/burlercli#burlerCLI.wireStandalone`
- `internal/weaverengine#ResetDeps`
- `internal/battencli#TestPrimeShuttle_WiresTheReplyProbe`
- `internal/burlercli#TestRunCmd`

**After:**
- `2-shuttle-brokered-runner`
- `3-strandbroker-client`
- `4-reed-access-seam`

**Intent:**
D6 for the remaining caller packages the decision record lists: battencli/drive.go:569, battencli/cancelcmd.go:595, burlercli/wiring.go:143 and weavercli/wiring.go:47 build reed and the runner inline and now take them from `shuttleengines.Access`, with `creelcli.BrokerDial(location)` as the dial.

- `primeShuttle` (the tackler's and batten arbiter's shuttle) and `primeShuttleRunner` (the cancel verb's stop and the dobby's `ShuttleRunner`) build through the seam and keep every setter they call today.
  Inside a tent the tackler's ungated `StartGated(spec, nil)` becomes a broker start (D5) and the cancel verb's stop a broker `end`.
- `IntakeShuttle` (the intake agent's shuttle, which `lym board intake start` reaches through `boardcli/intakestart.go:151`) builds its runner and reed through the seam, so a tented intake start is an ungated broker start and its liveness reads `list`.
- `ArbiterStrandLive` reads the arbiter strands through the access's `Reed`, so a tented read answers from `list`.
- The other inline reed builders in battencli (`wire.go:118`, `:1008`, `:1319`, `:1375-1385`, `:1661`) lie in batten's arm, which the dobby drives on the host; `wire.go` is ratcheted at its length, and card 11's note names these sites.
- `wireHub` builds through the seam; its runner feeds `seatengine.RunnerShuttle` as today.
- `runCmd` refuses inside a tent (`tenting.Inside`) before it brings reed up, with `NoBrokerRequest` naming `lym burler run` and the host shell:
  a standalone burler run reads a profile file its caller names (`internal/burlercli/run.go:168-177`), so no broker request carries it (D5).
  The input that reaches the refusal is any `lym burler run` from a tented pane, hub or standalone; `wireStandalone`, which builds a detached runner over a directory outside any hub where no broker exists, is left as it is, since the refusal stops the run first.
  Burler inside a loom step runs in the step's host runner, never through this verb.
- `resetDepsFor` builds through the seam and passes its runner and `Reed` into `weaverengine.ResetDeps`; inside a tent the reset's `ProbeGated` joins by output files, its `StopStrand` sends `end`, and its status reads `list`.
  Weaver's run starts its batches gated (`weaverengine/run.go:511`), which the brokered runner refuses naming the host shell; inside a tent weaver runs only within a loom step's host runner.

What it lets through: nothing beyond the broker's requests; the only new refusal is burler's run inside a tent, bounded to the tent mark.
D8: outside a tent the seam answers the same reed engine and runner as the inline code, so `TestPrimeShuttle_WiresTheReplyProbe`, `TestRunCmd` and the packages' other tests pass unchanged.
The refusal is a single branch that guards nothing critical and the brokered paths are held by cards 2 and 4, so this card adds no test.

`doc.go` of burlercli names the in-tent refusal of `run`; weavercli's names the seam its reset is built through.

**ImpactSummary:** seven wiring sites call the seam with the same inputs; burler's run gains one in-tent refusal; no output or signature changes.
