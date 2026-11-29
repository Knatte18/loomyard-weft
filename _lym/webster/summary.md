# Fabric core: teardown rules moved into `internal/fabriccore`

Every batch was recorded `done`.
The final batch's head is `c15d504a1a92785094e996af7797083bc2a790f9`.
The descriptions below are the plan's card intents.
Parent decisions 6 (card 3) and 7 (card 2) were in force over the card text.
No digest listed a departure or a rename.

Each batch's deviations are the scope guard's list of files changed outside the batch's own targets, and are informational.

## 01-teardown-job-core

The teardown job type and the wording of failed remote steps and pending records move into the core.

- Head: `7ed0183e4a8355fc6fab757a0eb847fc9780437b`
- Deviations: `internal/fabriccore/teardownjob.go`, `internal/fabricengine/remoteteardown.go`
- Departures: none

## 02-teardown-child-rule

The teardown child's remote steps become a core rule over its own snapshot, with tag pushes before any origin delete.

- Head: `2486060d497d20e34e0c573cde5aca46074841ca`
- Deviations: `internal/fabriccore/teardownchild.go`, `internal/fabriccore/teardownchild_test.go`,
  `internal/fabricengine/export_test.go`, `internal/fabricengine/remoteteardown.go`,
  `internal/fabricengine/remoteteardown_integration_test.go`, `internal/fabricengine/remove_archive_integration_test.go`
- Departures: none

## 03-remove-rule

Remove's refusals, action list and job verdicts move into the core.

- Head: `055940c6c178d8c9659a73c0a3fd9808a6a2ccf3`
- Deviations: `internal/fabriccore/removal.go`, `internal/fabriccore/removal_test.go`, `internal/fabricengine/remove.go`,
  `internal/fabricengine/remove_refusal_remedy_integration_test.go`,
  `internal/fabricengine/remove_snapshot_integration_test.go`
- Departures: none

## 04-cleanup-rule

Cleanup's primary-branch rule, classification and per-orphan rule move into the core,
as do the remote-warp sweep's kept reasons and per-candidate rule.

- Head: `9b64607b754d4e73dff40f4d2289b2b9820b1468`
- Deviations: `internal/fabriccore/cleanup.go`, `internal/fabriccore/cleanup_test.go`,
  `internal/fabriccore/remotewarp.go`, `internal/fabriccore/remotewarp_test.go`, `internal/fabricengine/archive.go`,
  `internal/fabricengine/cleanup.go`, `internal/fabricengine/cleanupremotewarp.go`,
  `internal/fabricengine/livestate_verbs_test.go`
- Departures: none

## 06-prune-rule

Prune's passes and verdicts move into the core, as do the owner archive's rules,
and the archive-parent test rows move to `internal/pairteardown`.

- Head: `85961ceab3688e11b430eb34c31947677f3fc1a6`
- Deviations: `internal/fabriccore/prune.go`, `internal/fabricengine/prune.go`
- Departures: none

## 08-remote-leftover-rule

Add's leftover judgements move into the core, as do the detached push's skip order and the teardown lock refusal.

- Head: `c15d504a1a92785094e996af7797083bc2a790f9`
- Deviations: `internal/fabriccore/remoteleftover.go`, `internal/fabricengine/remoteleftover.go`
- Departures: none


## Integration suite triage

The `final` gate failed, but webster's triage did not attribute the failure to this run.

Flaky (passed on rerun):

- `github.com/Knatte18/loomyard/internal/battencli`
