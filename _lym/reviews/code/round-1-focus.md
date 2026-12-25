---
round: 1
focus:
  - "internal/configengine/layers.go, machineMoveWayForward: do the printed commands run as written from the state the refusal is raised in? Follow `lym config <module> --layer machine --unset <old key>` and both `--set` forms through the config verb, with the old key still in the machine override, including a nested old key, a module outside the hub's prime, and a destination that is a machine key, a non-machine key, or takes a different value shape."
  - "internal/configengine/layers.go, ValidateMachine: how does the new MovedKeyIn check order against the retired-key admission and against ValidateLocal's handling of the same spec? Settle the cases of a key both moved and retired, several moved keys in one document, and an unparseable or non-mapping document."
  - "internal/dobbyengine/autonomyfold.go, stricterVerdict and planCellFold: the helper's contract changed for empty and unknown verdicts. Check every caller against the new doc comment, and whether the fold's result and report lines hold for both name orders, including an unknown, empty or non-string entry on either side."
  - "internal/dobbyengine/intake.go, intakeStep and concludeIntake: with a failed level read, does every path that concludes an intake now owe the line, and does the joined error keep what the step's caller does with it? Check the rewritten doc comment against what concludeIntake does at the halts level."
  - "internal/dobbyengine/autonomyfold_test.go, intake_test.go and configengine/layers_test.go: would each new case fail without its fix, and does the intake case leave the surrounding subtest still checking what its name says?"
---

Seed focus for round 1, drawn from the decision record and the diff of its four commits. No round has been reviewed yet, so each entry is an open question.
