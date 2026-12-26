---
round: 1
entries:
  - key: ask-end-test-stubs-own-verb
    status: closed
    finding: F2
    reason: "a2e3053e9: askEndRows' lym wrapper records its arguments and execs the lymbin.Build binary, the test's own RecordAskEnd call and STUB_STDIN are gone, and the row passes at tier1."
---
