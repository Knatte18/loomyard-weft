# Fixing code review round 1, F1

The finding's premise and fix considered only GitHub writes.
Narrowing the tented halt let `PR-Review` reach the record removal inside a tent, whose commit is pushed synchronously and would have been refused there.
The `landingshed` tests fake `CommitRecord`, so they passed; only the self-check forks caught it.
