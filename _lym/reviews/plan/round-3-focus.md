---
round: 3
focus:
  - "Card 28 (_lym/plan/28-loomshed-redfirst-rules.md) with the card 30 deletion of TestRedFirstGate_VerdictPerLabelRecordAndExitCode: redFirstFailure in internal/loomshed/redfirstgate.go decides per failed run whether the gate is Terminal and which way forward the findings name (timed out, unjudged including a runner crash, green exit gateslot.RedFirstGreenExit, no-test exit, any other code). Does every one of these outcomes, both the Terminal value and the named way forward, stay asserted by a row or a kept test, and would that assertion fail if the code that sets Terminal were broken?"
  - "Card 36 (_lym/plan/36-shedadapters-producer-rules.md), decideHalf: a fork-count mismatch error arrives with the reviewer outcome done (concludeReview and acceptReview in internal/burlerengine/review.go), and BurlerReviewProducer.Call and probeLiveReview test the error before the outcome. Does the card state a precedence under which the mismatch arms are reached on the first attempt, a later attempt and a resume probe, and do the TestDecideHalf rows hold that shape?"
---
Both entries name a place where the plan's staged verdict must keep a behaviour the current code has.
