---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "No change made, as the finding's own fallback allows. ReserveAccount is reached only through battencli.AdmitTaskStart (internal/battencli/accountpick.go:100), which internal/beamcli/dobbydeps.go:553 calls for a task slug. That path needs a board entry, a recipe and the account engine, so no verb reaches it without a task run that starts a Claude session. The lock-file probes stay."
  - id: F3
    disposition: fixed
    reason: "Fixed as proposed in TestArea (internal/areacli/area_test.go): a new subtest runs lym s from the prime over the running area and asserts the output holds no hub refusal. Not run: the gate skipped TestArea on this kernel (Landlock ABI 3, area_test.go:558)."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

F1 is a `decision`-class finding and went to the parent; it is not in this report.

## Changes

- F2: nothing changed; see the disposition's reason.
- F3: commit e6e8e5f9d adds the subtest `TheShortcutFromAHostShellIsNotRefusedAsAHostVerb` to `internal/areacli/area_test.go`, after the beam-start subtest.
  It runs `lym s` from the prime and fails when the output holds `is an area hub`.
  Not red-checked: tier 2 skipped `TestArea` on this kernel (`area_test.go:558`: an area needs Landlock ABI 9, this one answers ABI 3).
  The new subtest compiles: `go vet ./internal/areacli` passes.
- F4: commit 2de587bda; `RestrictionToMeasure`'s doc now names lym's machine-wide Claude account directory.
- F5: commit 622a19727; `internal/areacli/doc.go` states that a shortcut is exempt when one of its argvs is, and then runs only those argvs.
- F6: commit cb36ae744; `SSHAgentSocket` is now set in the shared roots and `SSH_AUTH_SOCK=/run/user/1000/gcr/ssh` sits last in the want of `AreaEnvKeepsTheAllowListAndSetsTheRoots`, whose host input carries another `SSH_AUTH_SOCK`.
  The narrow subtest and its `slices` and `strings` imports are deleted.
  Red-checked `TestEnv/AreaEnvKeepsTheAllowListAndSetsTheRoots` through tier 0: with `internal/areaengine/env.go`'s socket branch disabled it failed on the missing `SSH_AUTH_SOCK` line; the branch is restored and `git diff` showed only the intended changes.

`lym loom lint-comments` passes on the change.

## Self-check

- fix-code-correctness, MEDIUM: the F3 subtest is not shown to run, and its comment that attach ends without a terminal is an assumption. Deferred: it needs a host with Landlock ABI 9 to run.
- fix-code-correctness, LOW: the F3 subtest runs a bare `beam start` before later subtests; no effect found on them. No change.
- fix-proposal, LOW: the F3 subtest discards the exit code, so it also passes when `lym s` fails for another reason. Intended: the attach step may fail without a terminal, and the test asserts only the absence of the hub refusal. No change.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- Run of the F3 subtest (the self-check's MEDIUM): `TestArea` skips on a kernel below Landlock ABI 9. What closes it: a run of `lym gate test --tier 2 ./internal/areacli` on a host with ABI 9, which the operator or parent can arrange. If `lym s` blocks at the attach step there, the subtest fails by the `lymTimeout` of `rig.run` and needs the attach step cut out.

## Rulings

None.
