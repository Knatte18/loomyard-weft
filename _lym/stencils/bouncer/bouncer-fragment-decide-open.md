<!-- This is the decide step of the Bouncer's escalation brief for a round below its perch's hard cap.
     renderEscalation picks it over bouncer-fragment-decide-capped, fills its marker {{.slug}} and passes the result as the brief's decide_options marker, after the step's number.
lym-stencil: sha256=19174f1c7dc70777d639ae18b26370f37d224173fb6edb4f597cecd2e56075e6 build=35508e5f894ddcd35424ead701f16067e16d141d time=2026-12-18T16:15:38Z -->

Record the segment's outcome with exactly one of:
   - `lym loom circling accept {{.slug}}` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue {{.slug}}` runs one more round.
