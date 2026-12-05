## Goal

```markdown
## Seen (orch, 2026-12-05)

The language table moves the gate, shell guard, landing, farm and plan checks onto table rows,
and the tier0 literal scan in `internal/langtable/literalscan_enforcement_test.go` catches a new language literal outside them.
Its `literalExemptions` list lets several places keep a Go literal as "lym's own Go tooling":
`internal/commentlint/`, `internal/testcover/`, `internal/failuretrace/`, `internal/weaverengine/verify.go`,
`internal/websterengine/verifygate.go` and `modulePathOf` in `internal/gatecli/tierrun.go`.
Several of them may run on any hub's worktree, not only on lym's own code:
the implementers' verify runs in every run of every hub, and a failure trace reads whatever a gate run failed on.
On a python or C# hub, a `go.mod` read there is a Go assumption the scan lets through.

## Decision (orch under full autonomy, 2026-12-05)

This task decides whether lym is language-agnostic enough for P1's python tasks.

- For each exemption named "lym's own Go tooling", find where the code runs:
  only on lym's own repository, or on any hub's worktree.
- One that runs on any hub's worktree reads its language through the language table's row, and its exemption goes.
- One that runs only on lym's own repository keeps its exemption, with a `Why` that says where it runs.
- Check the rest of `internal/gatecli/tierrun.go` for a `go.mod` read outside `modulePathOf`.
- Check that each exemption for a go kind (scope, red-first, plan or gate extras) is reached only when that kind is chosen,
  so a python or C# hub never reaches it.
- Report in the change description which exemptions stay and why.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - comment-lint-silent-no-read (class design, severity MEDIUM, open in rounds 1)
  - go-kind-sites-reached-outside-kind (class decision, severity MEDIUM, open in rounds 1)
  - merge-danger-door-two-way (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
