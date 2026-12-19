---
round: 2
focus:
  - "Test coverage against D4 and D5: for every test in internal/gatecli's test files, tier0 and tier1, that no card names, settle whether D4 or D5 asks for it to be folded, moved or deleted, and if not, why it stays."
  - "Deletions and their covers: for each test that cards 11 and 14 delete or narrow, read the whole test and the cover the card names, and settle whether each check still has a test that fails once the covered code breaks."
  - "Moved bodies: for every test cards 8 and 10 merge or move as a step, read the whole body and its file, and settle whether build constraints, platform skips, parallel and Setenv calls, shared hub state and file headers still hold at the destination."
  - "Rig completeness against D3: search all internal/gatecli test files for hub seeders, config writers and step runners declared outside the rig files card 1 sets up, and settle for each whether the plan moves it or states why it stays."
  - "Line goal against D1: does 00-overview.md show, with figures per card, that neither internal/gatecli nor internal/reportengine gains test lines and that internal/gatecli loses some, and are those figures reachable with the tests the cards keep?"
  - "Test counts: recompute the figures in 00-overview.md's test-count decision and the count lines of cards 2, 4, 5, 9, 11 and 13 as internal/testreach counts them, top-level tests plus every literal Run call."
---

Each entry names ground that has not been read whole or where the plan's figures and coverage need a fresh check.
