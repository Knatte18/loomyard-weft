---
round: 1
focus:
  - "internal/kwinplace/flow.go logPlaced against the decision record's Goal: settle whether the line reports where the window stands as KWin reports it after the move, in every way a placement that applies can end, including a record failure after the apply and an apply that returns an error after moving the window."
  - "internal/kwinplace/apply.js and logPlaced: settle what desktop, output and tile mean when KWin did not carry out the move as planned (another desktop, another output, on all desktops, window absent from the report), and whether the logged tile index, computed over the target desktop's tiles only, can be read wrongly against the logged desktop or output."
  - "internal/kwinplace/apply.js report timing: settle whether the desktops, output and tile read in the same script run as the move are current values, given what AppliedWindow's comment in snapshot.go says about Frame lagging."
  - "internal/kwinplace/flow_test.go and contract_test.go: settle whether the changed tests would fail if logPlaced reported planned values in place of reported ones, whether the reshaped log assertions still check what each case checked before, and whether the changed appliedReport fake changes what other tests that use it exercise."
  - "Every producer and recording of apply window lines in internal/kwinplace (testdata, fakes, parsers, contract tests): settle whether any was left without the new output field."
  - "New comments in flow.go, doc.go and snapshot.go: settle whether they match what the code does and follow the repository's comment convention."
---

Seed focus only; no round has been judged.
The diff is one commit touching six files in internal/kwinplace.
The decision record holds a Goal and no filled Scope, Decisions or Rulings, so the Goal's Seen and Idea are the answer key.
