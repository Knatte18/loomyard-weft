---
round: 1
focus:
  - "internal/shedadapters/capgrant.go GrantedHardCap: the fresh-or-carried test re-hashes the escalation record at grant.Round. Trace every writer of that record (writeEscalation, a re-escalation of the same round, retiring a continue, an amendment) and settle whether the cap stays raised from the grant until the granted extra round has run and been judged, across the continue verb, resume and the Bouncer."
  - "GrantedHardCap for a carried grant (hardCap + 1) against round numbers that carry on across generations: settle whether a run can still be told an extra round exists, or hold a grant, when none can run, as the Goal in the decision record describes; compare with how escalationfacts.go and shedarbiter judge a grant carried."
  - "Every reader of the cap (the continue verb, Bouncer.atHardCap including the amendment clamp, RecordInScopeContinue, arbiterstop, shedarbiter, escalation briefs and notices): settle whether each agrees with the raised-cap rule, and whether the grant still buys exactly one round when the granted round is below, at or past the cap."
  - "Root cause and tests: settle whether the commit's Root-Cause explains the reported refusal (check the actual escalated round and cap the Goal names), whether the new Bouncer case and the circlingFake's grantedHardCap stub exercise the max(hardCap, round) + 1 behaviour and the carried-grant and unreadable branches, and whether the continue verb's own refusal at a past-cap round is covered."
  - "Stated behaviour: settle whether the prose in docs/overview.md, the loom arbiter stencil, the circling continue help text, the refusal message and the doc comments says the same rule as the code, including the carried-grant case."
---

Seed focus from the diff of b94ba3998 and 2ca38f05c. The change moves the grant from a fixed one-round addition to a cap derived from the granted round, so the lifecycle of the record it derives this from is where to look first.
