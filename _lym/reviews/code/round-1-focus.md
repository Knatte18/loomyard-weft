---
round: 1
focus:
  - "internal/dobbyengine/severe.go: does a chase of a severe kind cover every later stall at its stop or running row, and a slow-kind chase only slow kinds, with a later severe stall at that key still chased and laddered?"
  - "internal/dobbyengine/severe.go: does a cover end when its covering stall ends, so each still-standing covered stall and each later stall is chased from that moment on its own kind's interval?"
  - "internal/dobbyengine/severe.go: a covering stall held by a pause covers nothing after the lift; is each never-chased covered stall chased from the lift as liftStall treats an unchased stall, and posted as severe one interval later under full only for severe kinds?"
  - "internal/dobbyengine/severe.go and the dobby state record: does a chased stall leave the severe memory when it ends, and does a restarted dobby repeat no chase or severe post, with the stall's key and kind kept in the memory?"
  - "internal/dobbyengine: do the new kinds measure their chase and severe intervals on awake time (pauserecord.AwakeSince over the sleeps) while the three existing kinds keep wall-clock intervals?"
  - "internal/dobbyengine/runstall.go and stopstall.go: does each chase line name the run, what is stuck, since when and its kind's D9 action, and does each stall record its place consistently for stop keys and rows?"
  - "contracts/orchrole/role-autonomy.md Chases section: does it name each new kind with the action D9 gives it, and do the doc.go and role text avoid naming the tooling?"
  - "internal/dobbyengine/severe_test.go: do the tests cover the acceptance criterion's rows (covers, restart, full-level severe post, pause hold, awake time across a sleep) without loosening an existing assertion, duplicating coverage or recomputing the expected value the way the code does?"
---

Seed focus from the decision record's D1 and D9 and the acceptance criterion; the diff touches six files, mainly `severe.go` and its test.
