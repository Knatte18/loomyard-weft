---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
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
  - id: F8
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1: the key is written in full at each site the finding names, in `internal/gatecli/doc.go`, `internal/gatecli/scope.go` and `pattern/PATTERN-test-speed.md`.
- F2: `narrowDiffOnlyTiers` plans a guard step once it narrows a tier, with tier0's dir when the scope names no guard dir.
  The fact the fix left unverified is false as stated:
  the first call of the existing row plans no `guardInvocation`, since tier0 ran whole and its guard group is dropped.
  The row now seeds a tier1 guard test and expects its guard run in both calls.
- F3: the sentence on recordings now says the lower tiers keep their hand-written GitHub answers.
- F4: a narrowed call takes scope form `base`; `internal/gatecli/doc.go` names the narrowed tier beside tier0.
- F2 and F4 also needed `narrowDiffOnlyTiers` to return early under `--no-carry`:
  every tier then runs whole, so it must record no `base` form and plan no guard step.
- F5: `decodeTier` refuses `diff_only: true` beside `carry: false`; a `TestLoadConfig` row pins the refusal.
  `internal/gateslot/doc.go` and `template.yaml` state it.
- F6: the inert-only branch and its doc line are gone, and the inert-only behaviour is reworded in `internal/gatecli/doc.go`.
- F7: `docs/benchmarks/running-tests.md` names five tiers and describes `tier4`, with a command example.
- F8: the refusal says "a file of a tier above tier1".
  The same claim in `internal/impactset/guards.go`, `internal/impactset/doc.go` and `pattern/PATTERN-test-speed.md` is reworded too.

Red checks:

- `TestGateTest_Scopes/a_diff_only_tier_...` (tier1), with the line setting `sc.form` and `sc.guardStep` removed:
  failed on the missing `TestGuardOne` guard invocation of the first call and on `tier1 run record scope form = "all"; want base`.
- `TestLoadConfig/diff_only_beside_carry_false` (tier0), with the refusal disabled: failed with `LoadConfig() error = <nil>`.

Comment repair: the round's gate reported wrapped comment lines in `internal/gatecli/doc.go`,
`internal/gatecli/scope.go` and `internal/gateslot/tiers.go` before it ran any test.
Each is rewritten as whole sentences, one per line, in a commit of its own with no code change.

Gate: `lym gate test --tier 0 --tier 1 ./internal/gatecli ./internal/gateslot ./internal/impactset` passed after that repair
(1544 passed, 0 failed, 1 skipped).

Format repair: the round's verify then failed in its tier0 guard step on `TestGofmt_ModuleFilesAreFormatted`.
The F5 edit had dropped a space in the `TestLoadConfig` table of `internal/gateslot/config_test.go`.
`lym loom fmt` restored it, in a commit of its own.
`lym gate test --tier 0 ./internal/testkit ./internal/gateslot` passed afterwards (386 passed, 0 failed, 1 skipped).

## Self-check

All four forks returned a report.
The fixes are in one commit after the review's fix commits.
They add or change no test.

- fix-consistency, LOW, inert-only sentence in `internal/gatecli/doc.go` ignores `carry: false` tiers: fixed.
- fix-proposal, MEDIUM, the same sentence: fixed, merged with the line above.
- fix-consistency, LOW, `scope.guardStep` field comment stale: fixed.
- fix-affected-set, LOW, `--gate` help text and `RunsWhole` doc stale: fixed.
- fix-affected-set, LOW, `template.yaml` names the keys by leaf: fixed.
- fix-proposal, MEDIUM, a `diff_only` tier whose command takes no targets is narrowed, labelled `base` and can be refused: fixed differently.
  Such a tier is left out of the narrowing; the proposed "runs whole" notice is not printed,
  as no other unnarrowed tier of an all-scope call prints one.
- fix-code-correctness, LOW, the same tier: fixed differently, merged with the line above.
- fix-code-correctness, LOW, a guard run of a plain `finalize` call can notice that a package exemption can go: fixed.
  `checkBudget` gives a guard run no such notice.

## Disputed

## Deferred

## Rulings
