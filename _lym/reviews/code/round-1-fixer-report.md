---
dispositions:
  - id: F3
    disposition: fixed-differently
    reason: "Made the three proposed changes with a different wording for the end line. The proposed 'the lym binary reads unchanged' is false when a further deploy or a failed stat makes BinaryReplaced read false (internal/selfexec/selfexec.go:119-131), so the line reads 'the lym binary did not read replaced on this tick'."
---

## Changes

- F3, fixed differently, in `internal/dobbyengine/reexechold.go`:
  - the start line names the bound;
  - the line for the lift at the bound prints the time the hold stood;
  - a hold that ends on a tick that does not read the binary replaced logs a line with the time it stood;
  - the doc comment of `holdsPassesForReexec` names these lines.
- `internal/dobbyengine/passes_test.go`: the two hold subtests of `TestDrivePasses_ExitHandling` assert the hold's log lines, through a new `recordOwnLog` recorder that takes either rotate value.
- `_lym/landing/summary.md`: the logging bullet matches the new lines; `lym loom validate-description` passes.
- Commits: `162f28f81`, `d389e3742`.
- Gate: `lym gate test --guards ./internal/dobbyengine` and `lym loom lint-comments` pass on the committed tree.

Red-checks, each through `lym gate test --tier tier0 ./internal/dobbyengine -- -run TestDrivePasses_ExitHandling`:

- With the unchanged-reading line suppressed and the lift line printing the constant bound, both hold subtests failed on their log-line assertion.
- After the wording change, with the end line suppressed again, `a_replaced_binary_holds_every_pass...` failed on its log-line assertion.

## Self-check

- fix-code-correctness, MEDIUM (end line states "reads unchanged" when it may not be): fixed with own wording, commit `d389e3742`.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM (same end line): merged with the correctness finding, fixed.
- fix-proposal, LOW (the start line's "for 5m0s at most" bounds one hold, not the total time passes are held): disputed, premise false. The line is written when one hold starts (`internal/dobbyengine/reexechold.go`, the `reexecHeldSince.IsZero()` branch), that hold lifts at the bound, and a hold cut short now logs its own end line before the next start line. Whether the bound restarts on a further deploy is the open F1.

## Disputed

None among the review's findings.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
