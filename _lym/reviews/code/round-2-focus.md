---
round: 2
focus:
  - "internal/gatecli/copies.go mergeCopies: does the merged record of a --copies tier run list every copy's GuardKills in copy order, as its own slice rather than one shared with copy 1's record?"
  - "internal/gatecli/farmattempt.go runFarmAttempt: does a finished farm run that goes through noVerdictResult keep result.GuardKills in the record it writes, converted the same way as the verdict branch?"
  - "internal/farmwire/messages.go ProtocolVersion against internal/farmwire/doc.go's rule that a run message's shape change bumps it: does every site that compares or pins the version agree after the GuardKill shape change?"
  - "_lym/landing/summary.md: do the Merge danger door and blast radius, and every claim about older farms or the protocol version, match what the diff does?"
---

Round 1 findings concerned the record's completeness across copies and the no-verdict path, the protocol bump, and the change description.
Round 2 checks that the fixes for those hold and introduce no new gap.
