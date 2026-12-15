---
round: 1
focus:
  - "internal/gatecli/farmmachine.go and farmssh.go: does the pairing record (key, packages) now live per machine rather than per hub path, with no remaining `Keys[hubPath]` / `Packages[hubPath]` lookups, and is a hub on a paired machine treated as paired without running the pair command?"
  - "internal/gatecli/farmmachine.go, pair.go, run.go: does a hub add only the packages its own gate needs (on first gate or through its own verb), and does the setup script carry the union across hubs? Check concurrent hubs writing the shared machine record and that one hub's packages are never dropped by another's write."
  - "internal/lymdirs/dirs.go and internal/farmcore/listener.go: where does the machine-wide record live, and is the location resolved the same way from every hub? Check the farmcore listener change against the farm-side contract and its test."
  - "Existing per-hub state: is there handling for records already written in the old per-hub layout (migration or deliberate fallback), and do tests cover it?"
  - "Tests (farm_test.go, listener_test.go, the two integration tests): do they still assert what their names say, and do they exercise two hubs on one machine sharing a pairing?"
  - "Docs and comments (farmdoc.go, doc.go files, farmthrottle.go): do they describe per-machine pairing consistently with the code, with no leftover per-hub wording?"
---

Seed focus for round 1. The decision record holds only the goal (pair once per machine, hubs add the packages they need, setup script carries the union); it has no rulings, so the diff is judged against that goal.
