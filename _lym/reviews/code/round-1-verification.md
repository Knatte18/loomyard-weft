---
round: 1
entries:
  - key: timed-host-rule-not-a-deployed-spec
    status: closed
    finding: F1
    reason: "7e3871558 (with 6f0a9fc6c) moves the rule to contracts/specs/gate-timed-host-spec.md, registers it, adds `lym gate timed-host-rule` via specverb.Command, has role-run-calls.md, autonomy-answerer.md and both darn Step 4 lists name the verb, and drops the fragment with its registry, embed and marker rows."
  - key: timed-host-job-missing-phrase-row
    status: closed
    finding: F2
    reason: "7e3871558 adds a jobPhraseRows entry in contracts/stencils/jobtexts_test.go owned by gate-timed-host-spec alone, with two lower-case phrases that only that spec holds; the tier-0 run of contracts/stencils passes."
---
