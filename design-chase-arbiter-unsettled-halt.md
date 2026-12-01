# The dobby chases an arbiter left without a driver and a halt with no settling action, batten-row halts included

`chase-arbiter-unsettled-halt` · Task · feature, dobby, shuttle, batten

Decision record: [Sketch](decision-chase-arbiter-unsettled-halt.md)

Depends on: [`usage-limit-wait`](design-usage-limit-wait.md), [`circling-decision-routes`](design-circling-decision-routes.md), [`project-chain-settings`](design-project-chain-settings.md)

Filed from the Sketch `full-autonomy-dobby-check`.

Takes: arbiter-render-first's render-first attempt order and newer-copy hand-over, whose stamped hand-overs and fallback hand-backs D5 tells apart; dobby-parked-runs' and plan-ahead-start's internal/dobbyengine, internal/beamcli and internal/battencli.
Delivers: D4 whole and D5's stall, batten read and severe-post widening: a shuttle lookup of a run's live strands by run and role (filtering the live reed strand names parsed through agentname for loomengine.ArbiterRole), wired as a dobby seam in internal/beamcli/dobbydeps.go; an arbiter attempt reader (envelope, strand_guid, deadline) for the pair's and the batten run's own arbiter directory; the arbiter stall opening after driverStartGrace of awake time and chased at once; the unsettled-halt stall for an unstamped halt chased after beam.halt_chase_min; the chase and severe post reading runs whose batten status is blocked, failed or awaiting from the prime's stop record and driver lock, as childHalt in internal/battencli/dobbynotice.go reads the pair's. Of D1 it builds the two kinds' stall records in the dobby state record under true and full; of D9 it builds the two kinds' chase line with the first action bullet's text, their awake-time intervals and their severe post under full one beam.halt_chase_min interval after the chase. D5's declared-wait readers are chase-idle-gate-overrun's, since only D6 and D8 honour them. The tier0 tests the D4 and D5 criteria name.
Exports: The shuttle live-strand lookup by run and role, the arbiter attempt reader and the batten-run halt view the later chase parts read.

The part changes these packages:

- internal/dobbyengine (about 600 changed lines)
- internal/beamcli (about 170 changed lines)
- internal/battencli (about 170 changed lines)
- internal/shuttleengine (about 110 changed lines)
