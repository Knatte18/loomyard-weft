---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The named builders moved into internal/boardcli/rig_test.go as proposed, and the rest of intakestrand_test.go (its engine-name constant, verdicts and issueNumbers) moved with them, so that file is removed instead of left holding two support helpers."
  - id: F6
    disposition: fixed-differently
    reason: "inbound_test.go stays in the file column of the hand-written `{` and Geometry row beside rig_test.go, not replaced by it, because inbound_test.go:593 still writes `{` into the forwarding file."
---

# Round 1 fixer report

## What changed

- **F1** (`ef781aadf`): `TestPromoteVerbs` has a row that promotes a note with the dependency `ghost`, requires the `dangling dependency` refusal and requires the entry to stay a note with no `depends_on`.
  Red-checked in tier0: with the `validateWrite` call removed from `promoteTo`, the row failed with `changed true, err <nil>` and the stored entry `kind "task", depends_on [ghost]`.
- **F2** (`ebd5219a9`): the `post --expect-reply` subtest of `TestCreelCLI` requires the posted log entry's `kind` to be `mail`.
  The key is rendered by `logEntryFields` in `internal/creelcli/cli.go`, not in `verbs.go` as the finding said.
  Red-checked in tier1: with `kind` dropped from that map, the subtest failed on the new assertion.
  It passed in tier1 with the code restored.
- **F3, F4** (`5185f2f91`): `refOf` and `boardEntryAt` are deleted, `newRenameBoard` builds through `newTestBoard` with a clock edit, and `newProjectBoard` is in `broadrig_test.go`.
- **F5** (`8ef03a009`): `internal/boardcli/rig_test.go` holds the intake flow's builders; `intakestrand_test.go` is removed.
- **F6** (`75573257b`, `9313aa6b4`): the stand-in inventory names `rig_test.go` for the moved `slackengine` fakes and for `creelengine`'s `Hubs` and `Bridge`.

The changed tests and the guard tests passed.
Later gate calls ran with `--host local`: the farm refused this hub's build.

## Gate finding after the first report

The verify command failed (`.lym/verify/verify-14.log`) before running tier1:
the farm on septim refused the hub's build, so the log reports no test failure.
No file changed for it.
`lym gate test --gate code-burler-fix --host local` passed on the committed tree.
The two `cmd/lym` tests that call named as not run, the file-length ratchet and the test-only-code guard, each passed when run alone.

## Self-check

- fix-code-correctness: no findings.
  Its note that `TestCreelCLI` had no green tier1 run after the restore was closed by running that subtest, which passed.
- fix-code-consistency, LOW: the `Hubs` and `Bridge` rows omitted other test files that use those fakes. Fixed (`9313aa6b4`).
- fix-proposal: no findings.

## Disputed

None.

## Deferred

No review finding.

The farm refusal stays: a verify run whose host is the farm fails the same way while the farm on septim runs a different `lym` build from this hub's
and this machine holds no verified release.
Closing it takes the operator's step the refusal names, installing a matching release on the farm machine, or a verify run on this machine.

## Handed to the parent

None.

## Rulings

None.
