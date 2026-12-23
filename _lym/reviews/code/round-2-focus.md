---
round: 2
focus:
  - "`sandboxedRoleRefusal` in `internal/fabriccli/roleguard.go` against the step in `contracts/specs/rewrite-coordinator-spec.md` that runs `lym fabric merge-in`: can the coordinator, a sampler session, run every merge verb that step can lead to, which other sessions does the guard now admit, and do the comments and `internal/fabriccli/roleguard_test.go` agree with it?"
  - "The commands in `contracts/specs/rewrite-coordinator-spec.md`: does each run as written from the coordinator's directory, with its required arguments and preconditions, including a second run of one area and a worktree anchored below its root?"
  - "The size of `git diff d5b66a9d1b44071740e2f7deb83e73a9fc180621..HEAD` against the task's cap of 1,500 changed lines, and the `## Size` and `## Tests` sections of `_lym/landing/summary.md`: do they match the current diff and the tests that were run?"
---
