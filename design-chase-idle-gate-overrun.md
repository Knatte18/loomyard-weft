# The dobby chases idle agents with no recorded wait, a gate or verify past its budget and a row that overran its usual time

`chase-idle-gate-overrun` · Task · feature, dobby, batten · draft

Decision record: [Sketch](decision-chase-idle-gate-overrun.md)

Depends on: [`chase-arbiter-unsettled-halt`](design-chase-arbiter-unsettled-halt.md), [`darn-gate-time-cut`](design-darn-gate-time-cut.md), [`dependency-await-realign`](design-dependency-await-realign.md), [`dobby-parked-runs`](design-dobby-parked-runs.md), [`plan-ahead-start`](design-plan-ahead-start.md)

Filed from the Sketch `full-autonomy-dobby-check`.

Takes: chase-arbiter-unsettled-halt's new kinds, run view and stall records; darn-gate-time-cut's verify marker (internal/verifytree/marker.go, Started) and gate slots; dependency-await-realign's plan-ahead parked mark (internal/loomshed/dependencyawait.go).
Delivers: D5's declared-wait readers, as D6 and D8 honour them: a wait-reminder row while running there, Beam-Await while running, the raddle split approval in interactive mode (proposed_session equal to session, no approval record), the plan-ahead record's parked mark while running, and runfsm's Parked state. D6 whole: the idle notice's condition opening a stall after the quiet window, chased beam.halt_chase_min of awake time later, a zero quiet window sending none, the notice unchanged. D7 whole: the gate-hold stall past the gate-hold factor times the largest tier timeout and the running verify marker's stall past beam.gate_hold_min of awake time, chased on the tick they open, the tick running the chase before the gate-hold notice, and the chase replacing the notice for autonomy true or full unless held by a pause or its send fails. D8 whole: the row-overrun bound from reportengine.ComputeTiming's TimingReport.Phases over a 30-day window through a seam wired in internal/beamcli, since internal/dobbyengine's seam allowlist keeps reportengine out, with the medians and their time in the state record, the named constants, the 60-minute floor and the 180-minute fallback. Of D1 it builds the three kinds' stall records under true and full; of D9 it builds their chase lines with the action bullets' text, their awake-time intervals and D7's severe post under full one beam.halt_chase_min interval after its chase, D6 and D8 never posted. The tier0 tests the D6, D7 and D8 criteria name.
Exports: The dobby's timing-medians seam and the declared-wait reading every chase kind can call.

The part changes these packages:

- internal/dobbyengine (about 780 changed lines)
- internal/beamcli (about 170 changed lines)
- internal/battencli (about 50 changed lines)
