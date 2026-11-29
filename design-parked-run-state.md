# A parked run: runfsm's Parked state, its reads, the goto admission and the --resume-parked pass

`parked-run-state` · Task · feature, shed, landing, fabric, loom, batten · draft

Decision record: [Sketch](decision-parked-run-state.md)

Depends on: [`ahead-await-merge`](design-ahead-await-merge.md), [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md)

Filed from the Sketch `pipelined-chain-planning`.

Takes: ahead-await-merge's park mark, committed in the plan-ahead record, and its merged tip and settled marks. Of D6 it builds: pairteardown.ReadRun reading the park mark from the committed HEAD of the pair's records checkout when the pair stands here, otherwise through a new fabric read of the plan-ahead record at the run's records-branch remote-tracking tip beside OriginRunStatus in internal/fabricengine/originreads.go; runfsm's Parked state in order below Landed, Cancelled, Cancelling and Paused and above Halted, Landing and Running; runfsm.Act's wait under the reason parked with its refusal and way forward; runfsm.Aside's Park; the goto admission told by the recipe owner that lets shedengine.Goto move a running run whose committed record holds a park mark while its driver lock and batten run lock are free; the park-mark clear in shedverbs.Spec's GotoAdmitted hook once the move is written, keyed on the mark, marking a record with a merged tip and not settled merged and settled on a goto to Plan-Write, and failing the goto after the move when the clear fails, with the same goto as its way forward; the park-mark clear on cancel and discard; the hidden --resume-parked flag on lym batten run, setting Park aside in batten's act check and passed through childStartArgs to a hidden flag of the inner lym loom start that sets it aside in refuseRestart, each admitted only when the parent's dobby state names the run, read through dobbyengine.ReadState as --continue-pass's check reads it, and refused otherwise with D6's way forward; Run-Shed under the flag spawning lym loom start whatever its respawn count says and resetting the count; lym batten run without the flag and lym loom resume refusing a parked run with that way forward. Every reader takes the state from runfsm.Judge.
Delivers: Parked as a runfsm state with its order, act answer and aside; ReadRun's park reads; the goto admission and clear; the --resume-parked flag through batten, Run-Shed and loom start; the tier0 tests the criteria name and tier1 tests of the refusals and gotos it builds.
Exports: runfsm.Parked, runfsm.ReasonParked and runfsm.Aside.Park; the hidden --resume-parked flag of lym batten run, which dobby-parked-runs passes from spawnPass.

The part changes these packages:

- internal/runfsm (about 150 changed lines)
- internal/pairteardown (about 150 changed lines)
- internal/fabricengine (about 100 changed lines)
- internal/shedengine (about 100 changed lines)
- internal/shedverbs (about 30 changed lines)
- internal/loomcli (about 300 changed lines)
- internal/battencli (about 250 changed lines)
- internal/battenshed (about 80 changed lines)
