---
round: 1
focus:
  - "internal/loomshed/raddlefile.go finish(): the Parked read now sits before Notify and halts the run on error. Settle whether a failed park read after the tasks are filed and released leaves the run resumable without refiling or re-releasing, and whether halting there, rather than sending the notice, is right."
  - "internal/loomcli/raddlewiring.go Parked: settle whether boardengine.NewParks(tasks).Of(slug) is the same park test ReleaseRaddleParts uses, so the named slugs are exactly the ones left unreleased. Check it at the point of the call (after release) and for tasks that landed meanwhile."
  - "internal/loomshed/raddlefile_test.go: settle whether the new tests cover both the no-park line, with no 'bar' clause, and the parked line, with the slugs named in order. Also whether they fail on the old wording, and whether the Parked-error halt path is tested."
  - "Wiring completeness: every constructor of RaddleFileDeps (loomcli, shedrecipe entries and fixture, envkit) and any other raddleFileDeps or doc.go mention gets the new Parked dep. Check for a missed call site or a stale doc."
  - "The decision record has empty Scope, Decisions and Acceptance sections. Settle whether the diff stays within the Goal: name parked tasks and drop the clause when none is parked. Check for extra behavior, and for other notices that carry the same unconditional park claim."
---

Seed focus for round 1, taken from the diff of seven files against the Goal in the decision record.
