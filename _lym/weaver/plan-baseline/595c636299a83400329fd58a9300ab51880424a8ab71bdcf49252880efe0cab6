# Card 7 — Webster takes reed through the seam and runs as the broker's webster kind in a tent

**Edit:**
- `internal/webstercli#websterCLI.wireHub`
- `internal/webstercli#websterCLI.wireStandalone`
- `internal/webstercli#websterCLI.runCmd`
- `internal/webstercli#websterCLI.fixVerifyDeps`

**Extends:**
- `internal/webstercli/doc.go`

**Uses:**
- `plan:internal/shuttleengines#Access`
- `plan:internal/shuttleengines#AccessSpec`
- `plan:internal/shuttleengine#Runner.RunKind`
- `plan:internal/shuttleengine#Runner.Brokered`
- `plan:internal/shuttleengine#NoBrokerRequest`
- `plan:internal/creelcli#BrokerDial`
- `internal/webstercli#websterCLI.setRunner`
- `internal/webstercli#websterCLI.runAndSync`
- `internal/strandbroker#KindWebster`
- `internal/gatefixer#Registrar`

**After:**
- `2-shuttle-brokered-runner`
- `3-strandbroker-client`
- `4-reed-access-seam`

**Intent:**
D5's `webster` kind from the tented side and D6 for webstercli/wiring.go:201 and :336.

`wireHub` builds through `shuttleengines.Access` with `creelcli.BrokerDial(loc)` as the dial, keeps every runner setter it calls today, and hands `setRunner` the access's runner, engine set and `Reed`.
`wireStandalone` refuses inside a tent with `NoBrokerRequest` naming webster's standalone mode and the host shell: a standalone directory belongs to no hub, so no broker serves it.

`runCmd` inside a tent, on a runner whose `Brokered` is true, skips the standalone reed bring-up and the in-process run, the call of `c.runAndSync` (`internal/webstercli/run.go:151`), the branch sitting ahead of it, and calls `RunKind(string(strandbroker.KindWebster), the worktree's name, 0)`.
The host runner runs `websterengine.Run` and its fabric sync for the worktree whole (strand-broker-daemon) and records the kind's answer as `outcome`, `stuck_reason`, `batches_done` and `summary_title`.
The webster kind carries no option, so `runCmd` first refuses `--fresh` inside a tent, before `RunKind`, through `NoBrokerRequest` naming `lym webster run --fresh` and the host shell; the reaching input is `lym webster run --fresh` from a tented pane (`internal/webstercli/run.go:107`, `:146`).
The verb decodes the kind's answer as its four keys `outcome`, `stuck_reason`, `batches_done` and `summary_title` (written by `runBrokeredWebster`, `internal/loomcli/brokerrun.go:137-142`), not as `websterengine.RunResult`, which declares no JSON tags, and writes those four in its envelope.
The tented envelope leaves out `fabricCommitted` and `warnings`, which the recorded answer does not carry (the in-process envelope at `internal/webstercli/run.go:157-164` holds both); a recorded error is written as RunE writes a run's error.
A join past its keep-warm cap prints the run id and exits 1; calling `lym webster run` again is answered with the same running run by the broker, so it joins (D5).

`fixVerifyDeps` hands `Registrar` an empty owner inside a tent, as the gate's card fixer does, since the broker registers the host runner itself and the listing carries no pane pid.
`fix-plan`, `fix-verify` and `recover-batch` start their fixers ungated through the brokered runner inside a tent.

What it lets through: a tented webster run is the broker's `webster` kind for the caller's own worktree, scoped by the broker (D4).
D8: outside a tent the seam answers the same values `wireHub` built, and `runCmd` takes today's path, so webstercli's tests pass unchanged.
The verb's branch only forwards to the brokered runner, whose join card 2's test holds, so this card adds no test.

`doc.go` names the seam, the tented run through the broker's `webster` kind and the standalone refusal.

**ImpactSummary:** webster's hub wiring calls the seam with the same inputs; run gains one tented branch; standalone wiring and fix-verify's registration each gain one in-tent branch; nothing changes outside a tent.
