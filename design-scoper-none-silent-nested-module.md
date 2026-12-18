# Gate fixes in gatecli: silent nested module under scoper none, extensionless renames, farm-lost test race

`scoper-none-silent-nested-module` · Task · enhancement, bug, gate, parsers, testkit, farm · draft

Depends on: [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md), [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md), [`loomcli-test-restructure`](design-loomcli-test-restructure.md), [`farm-skipped-tests-run-local`](design-farm-skipped-tests-run-local.md), [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md), [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md), [`hubforge-pair-templates`](design-hubforge-pair-templates.md), [`git-lookups-in-process`](design-git-lookups-in-process.md), [`costkit-kernel-counts`](design-costkit-kernel-counts.md), [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md), [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md), [`peer-start-root-steps`](design-peer-start-root-steps.md), [`peer-service-pairing`](design-peer-service-pairing.md), [`farm-release-swap-back`](design-farm-release-swap-back.md), [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md)

Three gate fixes in `internal/gatecli`, with the `internal/planparser` target fix B1 names.

## Scoper none skips a nested module silently (issue #489)

A tier0 call on a farm rig whose hub declared no scoper ran no nested Go module, and nothing on stderr said so.
A run can pass with tests never run.

When the scoper is `none` and the named targets reach a nested Go module that is then not run,
say so on stderr or in the result, naming the `scoper: go` setting.

## Card gate passes extensionless renames to go test (issue #488)

A card that lists extensionless data files (`neve-status`, the probe recordings) as renames made the gate pass each to `go test` as a package.
Tier0 failed on all of them, and no change to the card's code could clear it.

Confirm that the `internal/planparser` fix lands on main with a test for renamed extensionless files,
so that only Go package targets reach `go test`.

## Race in the place-tier farm-lost test (issue #486)

`TestPlaceTier_FarmRequestLostWithTheFarm` (`internal/gatecli`) hung a gate for the tier's timeout, through a race in the test's fake.
Raising `choicePeriod` in `farmchoice_test.go` is a timing change and may leave the race in place.

Remove the race in the test's fake,
and make the test fail quickly when the fake's event is missed instead of blocking until the tier timeout.
