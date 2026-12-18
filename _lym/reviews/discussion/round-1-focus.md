---
round: 1
focus:
  - "D2 and its Constraint facts: check against internal/hubforge and internal/fabriccore that every step which assumes a board under refs/heads/ (template check, relocation, fold, push) is covered on a one-repository base, and whether each git behaviour the design rests on, such as the push refspec override and refs/lym/ tracking, states its observed result and a pin."
  - "D3: check against the code whether a second clone built into the template survives packing and relocation (remotes, bindings, junctions, teardown, tracking state), and whether the catch-up, fold and second-board update order leaves both boards clean on both hub kinds."
  - "D2 and D3 as new declarations on hubforge.Shape and hubforge.Registration: does each state what it lets through or skips and what bounds it, including how a registration's slot key separates templates that differ only in the second clone?"
  - "D1 and D4: is the premise sound that the seven packages' pair builds can move onto registrations without changing what tests assert? Look for start states that a build function or a textual relocation cannot carry, such as process-wide changes, TempDir or Cleanup use, or state outside the template root."
  - "D7: does the named measurement (two tier 2 gate runs, the latest package_costs entry, the measured time) reach the changed path and isolate the part's own effect, and are the per-package targets grounded well enough given no trial run? Settle also what bounds the allowance to miss a target by naming tests."
  - "Acceptance criteria: check that every figure, doc statement and added test is named with its measured case or intent and tier, including the battencli figure D2 asks of part 1 and the runs it compares, and that the two new tier1 rows fit the test-economy rule."
  - "D6: does having the motif run file four parts stay within what a run's agent may create on the board, and are the part boundaries consistent with D9 and with the criteria that speak of each part?"
---

Seed focus for round 1. No round has been judged, and these entries name questions to settle, not verdicts.
The design rests mostly on hubforge and git behaviour (D2, D3) and on a measured saving (D7), so those come first.
