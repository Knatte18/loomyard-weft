---
round: 1
focus:
  - "D8 against the diff: `git diff 9f75b6735..HEAD` touches neither `internal/tenting/agentpolicy/grants.yaml` nor `go.mod`. Settle what D8 and the record's ruling on waiting for T2 (merge main, then bump to tenter v0.6.0) still require of this branch, including the acceptance criteria's tier-1 shipped-policy test and tenter-driven ref-write test."
  - "Statements about the grants against the shipped files at HEAD: check `pattern/PATTERN-tent-git-writes.md`, its `PATTERN.md` line, `internal/shuttleengine/doc.go`, the new refusal text in `tenterreach.go`/`tenter.go` and the commit messages against what `agentpolicy/grants.yaml` actually grants, and whether each named holding test exists and holds the rule it is cited for."
  - "The prime refusal (`checkStart` in `internal/shuttleengine/tenter.go`): D9 and D8 say a tented prime start is refused before tenter starts, on any layers. Settle what a prime launch or revival actually reports, given the refusal sits after `check` runs tenter and after its error returns, and the shipped policy's `git-commondir` pin; also whether anything prime-related is created or started first."
  - "The not-enforced path: settle whether every probe D9 adds (code store dirs, git shim root, host git policy root) is lifted where landlock is missing, including when another guarded path covering them, such as the per-user state directory, is also reported writable."
  - "Which starts D9's probes cover: `gitWrites` takes the code store dirs only from the checkout at `worktreeRoot`. Trace launch, revival and code run for roots that are a subdirectory, a hub or Bolt directory, or a main checkout, and for a `logs` directory that does not exist yet."
  - "The outdated-policy way forward (`OutdatedAgentPolicyWayForward`): settle whether it is right for every confinement that can reach it, code-run confinements and `git_check` config directories included, and whether following it clears the refusal with the policy this branch ships."
  - "D11: the acceptance criteria ask for a `closed-area` board note naming Bolt's common dir grants; check that it exists on the board."
---

Seeded from the decision record, the diff stat, the code diff and the new PATTERN file.

At seed time `main` was one commit ahead of the diff base (`1a67c514d`), and its `go.mod` required tenter v0.5.1, while this branch's `go.mod` required v0.5.0.
