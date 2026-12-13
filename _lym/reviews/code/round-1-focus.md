---
round: 1
focus:
  - "Long park and the respawn cap: follow a parked child through `innerRunProducer.Call` in internal/battenshed/innerrun.go over many passes, past the respawn cap. Settle what the row, the batten run and the orch see then, what budget is left for a real driver death after the dependencies land, and whether that meets the record's fix that a park is an expected state the run yields on. Check the doc.go paragraph and the commit message against what the code does."
  - "Halt and chase on the dobby side: the record says the dobby neither raises the park as a halt nor chases it. Trace what a yielding Run-Shed row and a driverless parked child look like to the dobby (stop notices, stall chases, piecer starts, batten status and wait reason) and settle whether any path still raises or chases the park."
  - "Coverage of the `parked` kind: find every route by which a start or resume of a parked run is refused (refuseByAct, refuseUndrivenResume, the resume-line path in internal/loomcli) and every caller that spawns or resumes a child's driver, including both Ahead-Await and Dependency-Await. Settle whether each emits or handles shedrun.StartParkedKind, and whether the comments on refuseByAct, ErrChildParked and StartParkedKind describe exactly those routes."
  - "The lenient verdict reader `parsePiecerVerdict` in internal/dobbyengine/piecer.go: run it against the shapes a piecer can write when strict YAML fails (quoted or block-scalar values, continuation lines that begin with a key word and a colon, repeated keys, leading prose, indented or differently cased keys, trailing comments, CRLF). Settle whether it can yield a wrong verdict, verb, why or question where the orch previously got the stop, and whether the values it keeps match what strict YAML would give."
  - "Format slips against the record's `never falls through` wording: settle which slips still reach the orch or lose text silently (including files that parse as YAML but not as intended, such as a `#` in why), what the piecer's stencil tells it to write, and whether a failure still says which field failed."
  - "Tests: settle whether the new cases in internal/battenshed/innerrun_test.go and internal/dobbyengine/piecer_test.go pin the behaviour the change claims (the park's wait reason, the unrecorded spawn, the parsed why and question text, the line-continuation and no-key branches), and would fail without the change."
---

Seeded from the decision record and the two commits in `3cad2e901..HEAD`.
The run has no plan, so the per-card check does not apply.
