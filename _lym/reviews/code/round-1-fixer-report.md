---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The package-level and lint rules are as proposed. The proposed `build` and `vet tierN` re-run, `lym gate test --tier N <package> -- -run '^$'`, was not used: internal/gateslot/template.yaml declares no tier command (`tiers: {}`), so nothing guarantees a hub's tier command compiles under the tag, and internal/gatecli/tierrun.go:584-590 drops from {test_targets} every package with no test of the tier, so the call can pass without compiling the failed package. A `vet tierN` failure is re-run as `go vet -tags tierN <packages>`, the command internal/gatecli/tiers.go:336 builds. A `build` failure is re-run as `lym gate test --tier N` over the named package or project with no filter, which runs the build step first."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## What changed

- F1, F2, F3 (`contracts/stencils/gatefix/gatefix-body-card.md`, commit `ca076f4d8`): the card fixer has one re-run per run label.
  A failed Go test is run with each level of its path anchored apart, metacharacters escaped and `'` written as `.`.
  It counts as checked only when the log holds its `--- PASS:` line.
  A nested module's package takes `-C`.
  F2 is fixed differently for `build` and `vet tierN`, as the frontmatter says.
- F4 (`internal/gatecli/cli.go`, commit `90c6c0339`): the long help names the `--gate card` exception.
  The added words took the long help past its 2000-byte cap, which failed `TestCLIForm_EveryCommand` in the round's gate.
  The repair, a later commit, drops "--card adds tier-skipped ones" from the same line.
  The "Guard step" section of `internal/gatecli/doc.go` already states that behaviour.
- F5 (`internal/gatecli/scope.go`, commit `a01b9a60b`): the `guardStep` comment says the card key's scope plans no guard step.
  It is two sentences instead of the proposed one, since the comment lint rejected the line break in that one.
- F6 (`internal/gatecli/scopes_integration_test.go`, commit `0872b3b30`): the vet row also runs `--gate card`, and the `--gate card` row also runs `--guards`.
  The `--guards` call follows a source edit, so the earlier green run is not carried over it.
- F7 (`_lym/landing/summary.md`, uncommitted record): Merge danger names the meaning change of `gate.gates.card`, why the door stays two-way, and the wider blast radius.
  The same file's descriptions of the fixer prompt and the tests were brought up to date.
- Self-check follow-up (`gatefix-body-card.md`, commit `f766b0c67`): a failed C# test has its own re-run, and the failed Go test rule covers `guard tier<N>`.

## Verification

- `lym gate test --tier 1 ./internal/gatecli -- -run '^TestGateTest_Scopes$'`: 64 passed, 0 failed.
- `lym gate test --tier 0 ./contracts/stencils ./internal/gatefixer ./internal/gatecli`, after the last prompt change: 881 passed, 0 failed, 28 skipped.
- `lym gate test --tier 0 ./cmd/lym ./internal/gatecli ./contracts/stencils`, after the help-length repair: 1225 passed, 0 failed, 42 skipped.
  The first verification runs left out `./cmd/lym`, which holds the help-length check.
- `go vet ./internal/gatecli`: clean.
- No test exercises the new prompt rules, and the C# re-run was not run against a C# project.

## Self-check

- fix-consistency, MEDIUM, the re-run rules are Go-only on a prompt C# hubs also get: fix with own change (added a C# test re-run).
- fix-consistency, LOW, the summary's `## Tests` omits the new assertions: fix as proposed.
- fix-code-correctness, LOW, no rule for a `guard tier<N>` run: fix with own change (the failed Go test rule names that label).
- fix-affected-set, LOW, same `guard tier<N>` gap: merged with the finding above.
- fix-proposal, MEDIUM, the F1 re-run does not work for C#: merged with the first finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
