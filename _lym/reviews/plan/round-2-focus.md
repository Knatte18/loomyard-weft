---
round: 2
focus:
  - "internal/reedengine tier0, cards 1 and 11 of _lym/plan/: after both cards, is every remaining top-level test function a D5 verb-family test, a D2 table, an existing table of a pure function or an enforcement test, as the acceptance criterion requires? Search the untagged _test.go files for installFakeTmux and installIfAbsentTmux and read each hit, including tests the redundancy report would not list."
  - "Cards that delete or empty test files, the reedengine tier2 cards 7 to 10 first: read each deleted file whole. Does the card give every top-level test in it a destination (subtest, serial companion, D2 table row) or a reason for dropping it? TestListSessions_RealTmux in internal/reedengine/overlay_integration_test.go is one test to trace."
  - "D4 and D6 in cards 7 to 10: read every reedengine tier2 test body those cards fold, for server-wide options, steps that stop the server, whole-set assertions and process-global state. Which subtests can share PackageServer, and does each card's text allow only those?"
  - "Family files the cards build from several test files: does any take in a platform-specific symbol or platform-dependent test without a build constraint or runtime.GOOS skip that keeps it compiling and behaving as before? Check test by test."
---

The last two entries cover ground that was not read test by test.
