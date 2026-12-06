# Plan after-change figures for a self-measuring change after landing

A change that alters the code of a `lym` verb cannot measure that verb's cost after the change from inside its own branch.
The installed `lym` still runs the old code until the change lands and is installed.
A branch build run against the live hub would make that build the hub's config writer.

This change adds that rule to the darn stencil fragments and to `internal/heddleengine/board-policy.md`.
Work that measures a verb its own change alters, such as the cost of a no-test `lym gate test` call, plans only its before figures in the branch.
The after measurement is filed as a separate follow-up item that depends on the change and runs once the landed `lym` is installed.

Closes #409

## Changes

- `contracts/stencils/darn/darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md` gain a paragraph with the rule:
  plan no after figures in the branch,
  tell the session that spawned the work that only before figures are planned,
  file the after measurement as a follow-up item that depends on this change,
  and name that follow-up in the change description's design decisions.
- Both fragments now open the measurement-approval sentence with "Before any measurement call" instead of "Before any of them".
  The old wording pointed back at the exemption sentence and would have read as pointing at the new rule.
- `internal/heddleengine/board-policy.md` states the same rule for whoever writes up such an item.

## Design decisions

- The rule keys on the change altering the code of the verb it measures, with `lym gate test` as the example, not on one verb by name.
- The paragraph is in both the plain and the gated fragment, since each carries its own copy of the measurement rules.
- The change is prose only; no Go code or config is touched.
  Tests read these files, so the stencil and policy text is not outside test coverage.

## To check by hand

- Compare the added paragraph in the two fragments; the two copies are meant to word the rule the same way.
- The tests that read these files, `contracts/stencils/markers_test.go`, `internal/heddleengine/render_test.go`
  and `internal/loomcli/wiring_darn_test.go`, were not run for this description; run them before merging.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
