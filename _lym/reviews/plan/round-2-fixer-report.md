---
dispositions:
  - id: F11
    disposition: fixed
  - id: F1
    disposition: fixed
---

# Fixer report, plan round 2

## Changes

- F11, `10-reedengine-server-flow.md`: `TestShowToggleOutcome` goes to `TestServerSerial_RealTmux`,
  whose doc comment names the version probe and its floor cache, `HOME` and the socket directory.
  The card red-checks the moved subtest.
  Read for the fix's unverified fact: the rows compare the exact recorded calls (`slacktoggle_test.go:78`), and the move keeps them.
- F1, `11-reedengine-redundancy-cut.md`, choice two of the fix: step 4 covers every tier0 test step 3 does not keep, fake-driven or not.
  Step 3 says what counts as a table of a pure function, which the criterion admits.
  `TestClockTicksFromAuxvReadsHostVector` is deleted rather than moved, with its dropped host check recorded.
  The stale grep and file lists are gone, and the citation check also covers a string that names a deleted test file.
  Unverified in the fix: that a moved subtest still fails once its code is broken; step 4 has each one seen to fail before the commit,
  except a subtest that skips on the executing host.
- `00-overview.md`: the opening paragraph and the family map follow the two changes.

No test was added or changed in this round, so nothing was red-checked and no gate ran.

## Self-check

- fix-consistency, MEDIUM, step 6 deletes `testmain_test.go`: fixed (merged with fix-proposal).
- fix-proposal, LOW, step 6 deletes `testmain_test.go`: fixed.
- fix-claims, MEDIUM, the `DeclaredRate` row does not hold the host fact: fixed differently.
  The deletion stays, since the fact is the kernel's and no rule of reed's; the card now says what is dropped and records it.
- fix-claims, MEDIUM, `unix.Auxv` is not Linux only: fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
