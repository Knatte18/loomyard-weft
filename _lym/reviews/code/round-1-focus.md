---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/accountreserve.go and its test: does admit-and-reserve read the ledger, samples and reservations and write the reservation inside one hold of the ledger's lock (internal/lock), and does a reservation lapse 10 minutes after it was written or last renewed?"
  - "internal/dobbyengine/starts.go, state.go and view.go: does a refused task stay unstarted for the next pass without a wait loop, does the overview name the account and forecast, and is an engine without the capability always admitted?"
  - "Reservation id path: does the id reach the run's first launch as its --launch id, is it renewed at start, and is it removed by the first status line call? Check that a later launch or a resume never reuses or leaks it."
  - "internal/shuttleengine/claudeengine/accountswitch.go, accountenv.go and resume.go: does a fresh auto launch pick anew, does a resume stay on the account the run directory records, and does a resume recorded on default or an unregistered number relaunch on a freshly resolved account with the transcript carried to it? Check the order of the record write and the transcript copy."
  - "Usage-limit relaunch: is auto decided from the resolved setting rather than the row, is the blocked account excluded after the block is recorded, and does a letter or a lone candidate still wait for the reset?"
  - "accountrow.go and accountkeeper.go: does a launch write only the row's pick record, is the pin marker written only by set <letter> in a task worktree and cleared by set auto, and does a row without the marker read as display only so it never overrides a changed entry account or task_account?"
  - "Worktree creation: does it only check that its setting resolves, refusing early with a way forward, and pick nothing? Are the old expiring-quota pick and threshold check fully removed, with no caller or reference left?"
  - "Pick order in pickorder.go: seven_day reset first, no-seven_day reading last, tie to the most five_hour room, tie to the first letter, and with none admitting the most room in the tightest window. Does an admission by dobby and the later pick agree on candidate set and order?"
  - "Provider seam: do dobby, batten and board reach the forecast, pick, ledger and admission only through shuttleengine's account capability, with no import of claudeengine?"
  - "Docs landed in the diff: claudeengine/doc.go, the beam and claude templates' comments and docs/overview.md's account passage describe letters, auto, task_account, the forecast and the pacing keys, and no longer name default or the thresholds. Check each criterion against the text as the diff leaves it."
  - "Tests against the economy rule: accountreserve_test.go, starts_test.go, view_test.go and the changed claudeengine tests. Look for duplicated coverage, tautological expectations computed by the code under test, and loosened or removed assertions in tests that exist at the review base."
---

Seeded from the decision record's D9 and D10 and the diff's file list.
Entries name where to look and what to settle, and carry no verdicts.
