# fabric core: push classification, retries, origin reconcile and failed-push records move to the core

Every batch recorded `done`, ending at head `4ac8ea21aae216966aae009c2967fb4b47fffdd7`.
No batch reported a departure or a rename off the plan, and no batch was recovered.

The scope guard's deviations are the files it found changed outside a batch's targets.
They are informational.

## 01-core-required-seams

The required-seam snapshot fact and its refusal rule, shed's status codec verdict, and fabric's required-seam setters and installer.

Deviations: `internal/fabricengine/requiredseams.go`.

## 04-origin-reads-seams

Origin status reads return bytes through the seams and refuse an unset seam.

Deviations: none.

## 05-failed-push-core

The failed-push record's merge, notice, way forward and filters, the push lock holder clause and the coalescing progress test move to the core.

Deviations: `internal/fabriccore/failedpush.go`.

## 07-push-side-core

`pushClassified` runs as a core rule with wait and retry-seam actions.

Deviations: `internal/fabriccore/pushside.go`, `internal/fabricengine/pushclassified.go`, `internal/fabricengine/pushdeferral_integration_test.go`.

## 08-pair-push-core

The pair push's records-side loop and the pusher's local reads move to the core.

Deviations: `internal/fabriccore/pairpush.go`, `internal/fabricengine/pushanchored_integration_test.go`, `internal/fabricengine/pusherreads.go`, `internal/fabricengine/pusherreads_integration_test.go`.

## 09-origin-judge-core

`ReconcileOrigin`'s judging runs as core phases under the engine's locks.

Deviations: `internal/fabriccore/failedpush_test.go`, `internal/fabriccore/originjudge.go`, `internal/fabricengine/export_test.go`, `internal/fabricengine/originjudge.go`, `internal/fabricengine/originreconcile.go`, `internal/fabricengine/originreconcile_integration_test.go`.

## 10-origin-ended-core

The removal of ended runs is a core rule with teardown seam calls, and the reconcile's move order and verdicts come from the core.

Deviations: `internal/fabriccore/originended.go`, `internal/fabriccore/originmoves.go`, `internal/fabricengine/originreconcileended.go`, `internal/fabricengine/originreconcilemoves.go`.

## 12-board-test-moves

Tests resting on the board's replay move to `internal/boardengine`.

Deviations: `internal/boardengine/originreconcile_integration_test.go`, `internal/fabricengine/originreconcileended_integration_test.go`, `internal/fabricengine/originreconcilemoves_integration_test.go`, `internal/fabricengine/pushanchored_integration_test.go`, `internal/fabricengine/pushclasses_integration_test.go`, `internal/fabricengine/rejectedtakeover_integration_test.go`.
