<!-- This is the decide step of the Bouncer's escalation brief for a round at or past its perch's hard cap.
     renderEscalation picks it over bouncer-fragment-decide-open, fills its marker {{.slug}} and passes the result as the brief's decide_options marker, after the step's number.
lym-stencil: sha256=de8ca60eb10f8879429c7bc32a9d7d47e3bb1bcf02de95c0f251997eebb8c729 build=35508e5f894ddcd35424ead701f16067e16d141d time=2026-12-18T16:15:38Z -->

Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept {{.slug}}` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
