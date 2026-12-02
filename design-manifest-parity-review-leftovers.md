# Fix the launch-manifest-parity review findings left on main

`manifest-parity-review-leftovers` · Task · bug, shuttle, pattern · running · Code-Burler-Review

## Seen

The bench `weaver-bench-quality-review` (`docs/research/weaver-bench-quality-review.md`) reviewed a fresh Weaver run of the landed plan `launch-manifest-parity`.
Its findings were checked against the landed commit `3bbc92a0e` by reading its code.
These hold on main:

- F1, blocking: the manifest keys are declared once in each engine, against PATTERN-code-conventions' named-constant rule.
- F4, blocking: the way forward for a missing item is spelled in the verb and again in a test.
- F7, medium: the verb's engine wiring is untested.
- F9, low: a failed read of the file entries drops the passages.
- F13, low: no test asserts that the reference manifests hold anything.
- F14, low: no test pins the assistant and fanned burler seats.
- F15, low: no test pins that a failed start keeps no manifest copy.

In part:

- F5, medium: the parity fixture exercises no `refuse_raw` row.
- F8, medium: Claude's instruction-source keys are tested only at the repository root.

The review is at `docs/research/weaver-bench-quality-review/review.md`.

## Idea

Fix each in `internal/shuttleengine`, `internal/shuttleengines` and `internal/shuttleparity` as the review's finding text describes.
