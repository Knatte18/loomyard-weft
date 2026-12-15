## Goal

```markdown
## Seen

`arras` and `tapestry` merge the parent tip into the task and run the `landing` gate at Parent-Align (`internal/landingshed/parentalign.go`), before Drift-Verify and Code-Review.
Finalize merges the parent again and gates again before it lands.
`darn` has no Parent-Align row and lands fine.
The operator asks whether the row is still needed now that the farm makes gates fast (operator, 2026-12-15).

## Idea

From landed `arras` run records, read run nothing: for each Parent-Align, did its merge resolve a conflict, did its gate fail, and what did that save Code-Review and Finalize.
Price the row in hours and dollars.
Recommend keeping it, dropping it from `arras` as `darn` has, or keeping only its merge without the gate.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Parent-Align was meant for tapestry's long runs

Decision: Weigh Parent-Align by run length: it was built for tapestry, whose runs last far longer, so the parent moves more under them. Report on arras and tapestry apart, and say whether arras, being shorter, can drop it while tapestry keeps it.

Rationale: Operator, 2026-12-15: Parent-Align was mostly meant for tapestry, which runs far longer.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
