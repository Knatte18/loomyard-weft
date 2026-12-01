```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the board entry, and listed each goal point with the changes that build it.

**Decisions.** These are the goal points of the board entry's `## Idea`. The record has no `Added after Discussion` entries.
- G1: run the cheap repository-wide guards in the card gate as well as the batch gate, including guards outside the packages the card touches.
- G2: reconsider why a fast source scan such as the fslink one is landing-only.
- G3: alternatively, or as well, have plan writing and plan review check the names a card prescribes against those guards.

**Per change**
- C1: `internal/gatecli/scope.go` adds `guardTiers`, the `runTiers` extraction, `guardStep: true` for the card scope, the stderr line, and the `scanGuards` tier filter. Traces to G1.
- C2: the help text in `internal/gatecli/cli.go`, the `--card` flag text, `internal/gatecli/doc.go`, the scope.go comments and the comment in `internal/gateslot/template.yaml`. These are forced by C1, since each states the card-key guard behaviour. The shortening of the long help (commit 43f4e31) is forced by C1's added text pushing the help over the byte cap.
- C3: `internal/gatecli/scopes_integration_test.go`, three subtests updated. Forced by C1.
- C4: the move of `TestFslinkOnly_NoRawLinkCalls` from `cmd/lym/fslinkonly_test.go` to `internal/fslink/linkcalls_enforcement_test.go`, with `//lym:only` dropped. Traces to G2.
- C5: `pattern/PATTERN-lym-files.md`, the new scan location. Forced by C4.
- C6: the per-card and per-batch bullets of `contracts/specs/loom-plan-spec.md`. Forced by C1.
- C7: `contracts/stencils/weaver/weaver-template-batch.md` and `contracts/stencils/webster/webster-body-implementer.md`, where the guard-test deviation is sanctioned at a card gate. Forced by C1: a card gate that now fails on a guard outside the card's targets needs that fix sanctioned.
- C8: `pattern/PATTERN-test-speed.md`, first changed bullet (the card key's guard step runs its tiers' guards). Forced by C1.
- C9: `pattern/PATTERN-test-speed.md`, the new second bullet: "A whole-repository source scan that enforces one package's rule … lives in that package's tests, never in `cmd/lym`". This traces to no goal point. G2 asks to reconsider one scan's landing-only status, not to set a repository-wide placement rule for all guards. It is not forced either: C4 needs no general rule.

**Per decision**
- G1 is built by C1, with C2, C3, C6, C7 and C8 as forced edits. The tier-purity guard the board's `## Seen` names is not built (see finding 2).
- G2 is built by C4 and C5. C9 goes beyond it.
- G3 is built by no change. The goal offers it as "Alternatively, or as well", and the summary's "Design decisions" declines it with a reason. The alternative is permitted, so this is no finding.

**Findings**

1. MEDIUM · scope · `pattern/PATTERN-test-speed.md:136-137`
   - The diff adds a new repository-wide placement rule that no goal point asks for: such a scan lives in its package's tests, "never in `cmd/lym`".
   - Guards already in the repository break it. `TestNoUncontainedWrite_FabricengineProductionSource` in `cmd/lym/uncontainedwrite_test.go:101` is a whole-source scan enforcing one package's rule (`internal/fabricengine`), and it stays in `cmd/lym`.
   - Evidence: diff piece `008-pattern.diff`, the `+` lines for the new bullet; `cmd/lym/uncontainedwrite_test.go:1-3, 95-103`; board `## Idea`, which only says "Reconsider why a fast source scan such as the fslink one is landing-only".
   - Fix: drop the bullet. Alternatively, narrow it to a description of the fslink move, kept in `PATTERN-lym-files`, which C5 already does.

2. LOW · scope · `cmd/lym/tierpurity_test.go:90`
   - The board's `## Seen` names "The tier-purity guard in `cmd/lym` is not run by the card gate either" as one of the breaks G1 is to fix.
   - `TestTierPurity_UntaggedTestsSpawnNothing` keeps `//lym:only parent-align finalize`, so the card gate still skips it. The diff makes no change for it and no commit message gives a reason.
   - Only the summary's general line covers it: "The other landing-only `cmd/lym` guards keep their marker: each scans for several packages' rules". That reason does not obviously fit tier-purity, which enforces one test-tier invariant.
   - Evidence: `cmd/lym/tierpurity_test.go:89-90` (the `//lym:guard` and `//lym:only parent-align finalize` lines); board body `## Seen`, third bullet; `_lym/landing/summary.md`, "Design decisions", second bullet.
   - Fix: either give tier-purity the same review as the fslink scan, or state in a commit message or the summary why this guard stays landing-only.

Outside my lens: the shortened long help in `cli.go:373` drops "no failure" from the line about exit 75. That is a wording loss for the affected-set or handler reviewers to weigh.

Tool calls: none. My inherited context held everything this lens needed.
