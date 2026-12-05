---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1, commit 85948a977 (`internal/areacli/area_test.go`):
  - `StartBootsAServerInsideTheDomain` resolves `carried` with `filepath.EvalSymlinks` and compares every link against the resolved path.
  - Before the descendants loop it reads `/proc/<supervisor>/fd/*` and errors unless one link equals the resolved path, a positive control that the descriptor reached the area's boundary.
  - The inside-the-area loop reports a `Glob` error with `t.Fatal`, skips an `os.ErrNotExist` link and reports any other `os.Readlink` error with `t.Errorf`.
  - `errors` is imported.
- F2, commits 621facb89 and 00dd79bd0 (`internal/areaengine/doc.go`, `docs/overview.md`):
  - Both statements now name the launcher's socket to its supervisor as the one descriptor besides the standard streams that crosses into the area.
  - The follow-up commit rewords the next `doc.go` sentence to "The launcher's standard streams are `/dev/null`", which a fork showed would otherwise read as the socket being `/dev/null`.
  - It is a separate commit because it reaches a file the earlier F2 commit changed.
- Checks: `go vet ./internal/areacli ./internal/areaengine` and `lym loom lint-comments` are clean.
- Red-check: not done for the F1 assertions.
  `lym gate test --tier 2 ./internal/areacli -- -run 'TestArea$'` skipped `TestArea` because the host answers Landlock ABI 3 and the test needs ABI 9.
  So neither the new positive control nor the failure with `closeInheritedDescriptors` removed was observed.

## Self-check

- fix-code-correctness: no findings. It notes that a refused `readlink` on the supervisor's fd directory would fail the control falsely; only an ABI 9 run settles that.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal: LOW, the `doc.go` sentence after the F2 text read as if the socket were `/dev/null`. Fixed as proposed in 00dd79bd0.

Lens reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.
No fork returned without a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
