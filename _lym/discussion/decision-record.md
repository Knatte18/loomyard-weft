## Goal

```markdown
A green gate is read as the commit being sound while tests that judge the change never ran.
The work is in the gate (`internal/gatecli`).

## Targeted gates miss what the change breaks

- A branch's tmux recordings were stale from the commit that added a status bar field, and `lym gate test --guards ./internal/gatecli` passed over it.
  It failed only when `--guards` ran with no target, which took its scope from the whole branch diff, in `internal/landingshed` and `internal/testkit/tmuxrec`.
- A card added a package import that closed an import cycle through another package's test files.
  That card's gate passed, since it built none of the other package's tests, and the cycle showed only at a later card's gate.

Widen targeted gates to what the change can break:

- compile the test packages of the changed packages' importers, test imports included;
- let `--guards` with a target still run the guards whose inputs the branch diff touches, the tmux recordings among them.

## Card gates run no tier2

A card whose own test is tier2 passes its card gate without that test ever running, unless the agent thinks to run it separately.
Have the card gate run the tier2 tests a card adds or changes, or report that they were not run.
A run agent's tmux-tier call that names no package is refused.

## Farm gate passes over skipped tests

- On a farm host without the Landlock ABI, host git tests a task turned on skipped without failing the run.
- A card's tier2 test needed `--tier 2 --host local`, because on the farm host it skipped: tenter could not write its approval store there.

Have the farm gate report or fail on tests skipped for a missing host capability, or route packages that need Landlock or a writable tenter approval store to a host that has them.
The gate already matches skips that name Landlock or the user bus (`missingCapabilitySkip` in `internal/gatecli/counters.go`),
so first find which of the two cases above still passes on the current tree.

## Provenance

Issues #454, #459 and #458.
Run records: farm-throttle-switch/burler-code-r2.md, tent-git-host-runs/weaver-13-broker-run-host-kinds-a1.md, tent-git-host-runs/burler-code-r1.md.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - recording-tests-via-helper-missed (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
