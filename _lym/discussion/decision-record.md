## Goal

```markdown
## Aim

Rewrite the tests of `internal/fabriccli` the way 42172d7c2 rewrote `internal/fabricengine`: replace the narrow tests with a few broad flow tests that each build one fixture and walk a whole flow through it, asserting at each step.

## Why

`lym gate report` (2026-12-19) puts this package among the costliest in the gate: about 4918 git calls and 15 CPU seconds per tier run. Git process starts from per-test fixtures are the cost, as `docs/research/test-git-call-sources.md` found. The fabricengine rewrite is the one gate-speed change that cut a package by a large factor.

## Done when

- Every behaviour the old tests asserted is asserted by a flow test, or the change description names why it is dropped.
- The package's git calls per tier run, as `lym gate report` gives them, fall by at least half.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Option 1: broad flows, drop CLI re-tests of rules held lower down

Decision: Rewrite into a few broad flows on the '.' and '.+pair' templates, keep each verb's CLI contract, and drop the CLI re-tests of rules that fabriccore rows or fabricengine and pairteardown tests hold, naming each drop in the change description. A measured fall under half still lands, with the figure stated. For option 3, file a board note naming the remaining remote get-url and config --list call sites, only if they remain after df347ad19.

Rationale: Duplicate coverage of rules owned by lower layers is the narrow-test pile the operator rejects, and the cost is the verb runs, not the fixtures; the bar was an estimate set before the package was measured. df347ad19 already moved repository config and remote URL reads in process, so option 3's premise needs checking first.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - adopt-remote-no-origin-fork-rows-dropped (class scope, severity MEDIUM, open in rounds 1)
  - anchor-child-fork-across-parent-move-dropped (class scope, severity MEDIUM, open in rounds 1)
  - clone-empty-seam-warning-drop-unnamed (class scope, severity MEDIUM, open in rounds 1)
  - df347ad19-remaining-call-sites-unreported (class scope, severity MEDIUM, open in rounds 1)
  - remove-pushes-off-teardown-row-dropped (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
