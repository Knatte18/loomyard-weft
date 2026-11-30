# The dobby frees a parked run's slot, session and window, and resumes it before new starts

`dobby-parked-runs` · Task · feature, dobby, batten, hibernate, heddle · running · Code-Burler-Review

Decision record: [Sketch](decision-dobby-parked-runs.md)

Filed from the Sketch `pipelined-chain-planning`.

Takes: parked-run-state's runfsm.Parked, Aside.Park and --resume-parked flag. Of D6 it builds How the dobby treats a parked run and How it resumes, whole: no slot under beam.max_runs while Pending over the current depends_on lists a dependency, the run view setting NoSlot; a slot and no second resume while its resume pass is in flight in the dobby's own record or its driver lock is held; ending its processes through internal/runproc, its reed session and its Konsole window only while Pending lists a dependency and only after reading the committed park mark through runfsm.Judge; pass planning and run notices skipping it but for the resume cap's notice; the hub start, beam start and hibernate-wake reopen paths leaving it closed; its pair staying local; resuming a parked run with nothing pending, no resume pass in flight and no driver lock held, skipping one a pause or hold covers as PauseCovers does, before any new start and under the same beam.max_runs count, each resume taking a slot before the next is weighed; reopening its session and window as a start does and spawning its pass with --resume-parked through spawnPass (internal/beamcli/dobbydeps.go); counting resumes per run in the dobby state record, reset once the mark reads cleared or a dependency pending, and after respawnCap resumes with the mark still committed resuming no more and posting the dead-driver notice naming the cap, with the goto-to-own-row then resume way forward. It builds D10 whole.
Delivers: The dobby's parked-run handling and resume pass with the tier0 and tier2 tests the criteria name; the glossary line D10 gives in internal/heddleengine/glossary.md.
Exports: Nothing new beyond the dobby's behaviour; plan-ahead-start counts against the same slots.

The part changes these packages:

- internal/dobbyengine (about 800 changed lines)
- internal/beamcli (about 200 changed lines)
- internal/battencli (about 60 changed lines)
- internal/machinecli (about 30 changed lines)
- internal/hibernateengine (about 30 changed lines)
- internal/heddleengine (about 2 changed lines)

## Hub cap (orch, 2026-11-30, after `hub-wide-max-runs` landed `1e68c514c`)

A parked run also holds no slot under `beam.hub_max_runs`: the hub-wide count (`battencli.HubSlots`) leaves out a run the dobby treats as parked, the same way the `beam.max_runs` count does, and a resume takes a slot under both caps.

## Paused parked runs (orch, 2026-11-30, after `parked-run-state` landed `1aa403c9f`)

`lym tender resume` of a parked run that a pause intent holds sets the pause aside, reads Parked and refuses with the parked way forward, so the pause cannot be lifted while the run is parked.
The dobby's resume pass lifts such a pause or the refusal names a way that works: a paused parked run never waits on a resume that cannot come.
