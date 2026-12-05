# At full the dobby batches landings and lym settles into one report mail to the orch

`full-wake-flush` · Task · feature, dobby, orch, config, cwd, docs · running · Code-Burler-Review

Decision record: [Sketch](decision-full-wake-flush.md)

Filed from the Sketch `full-autonomy-real-rules`.

Takes: D1 whole but the piecer added entry, and D2 whole: the four D2 rows (orch-wake, arbiter-ruling, hard-cap-extend, landing-rerun) in internal/stopclass/actions.go, rendered into the orch's autonomy text and the overview's autonomy block; the keys beam.orch_wake_batched (batchable classes only, default landing and lym-settle) and beam.report_batch_min (default 60, at least 1) in beamsetting under the set-triage-keys row; the optional hub event fields class, beam and delivery beside the existing actor; the dobby's report flush with its mark under .lym named by lymdirs; class tags on every dobby event of the five classes, the hand-back halt event and run notices included; landnotice's owed line cleared only after the landing event's append succeeded. Per the added entry of 2026-12-05 on the piecer, a halted landing is a hand-back, never class landing.
Delivers: Every run event the dobby sends carries a class and a delivery; at full, listed classes go out as one creel mail per beam.report_batch_min; the four new rows answer as D2's table gives them.
Exports: stopclass actions orch-wake, arbiter-ruling, hard-cap-extend and landing-rerun with the setting key beam.orch_wake_batched; hubevents.Event and Draft fields Class, Beam and Delivery with the class constants hand-back, chase, run-notice, landing and lym-settle and the delivery values batched and wake. A later part tags its own lym-settle events through these fields and the existing Actor field, naming arbiter, tackler, piecer or lym.

The part changes these packages:

- internal/stopclass (about 90 changed lines)
- internal/hubevents (about 150 changed lines)
- internal/beamsetting (about 110 changed lines)
- internal/configengine (about 20 changed lines)
- internal/dobbyengine (about 750 changed lines)
- internal/beamcli (about 120 changed lines)
- internal/lymdirs (about 10 changed lines)
- docs (about 50 changed lines)
