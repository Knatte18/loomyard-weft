---
round: 3
focus:
  - "Waiting processes against the decision record's Goal: check whether the diff stops keeping alive a process that only waits for another (`loom drive` in `internal/loomcli/drivewiring.go`, the `--until-stop` keeper and its detached waiter in `internal/shedverbs/step.go`) and whether any verb loads less than before. Where it does not, check whether the record's `## Rulings` narrows the Goal and whether `## Not covered` in `_lym/landing/summary.md` matches the diff."
  - "Measurement against the decision record's Goal: check `_lym/landing/summary.md` for heap profiles of each long-lived lym process kind, anonymous-memory figures before and after for every kind and for one run's processes, the commit each measured binary was built from, and a stated target that agrees with the Goal or with a ruling in the record."
---

Both entries cover the parts of the Goal that are still in question.
