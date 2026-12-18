```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the decision record and checked each goal point for the changes that build it.

**Decisions.** The record has two goal points under `## Goal`. It has no `Added after Discussion` entries and an empty `## Rulings` section.
- **G1 (#487):** after the cold fixer returns, commit what it left uncommitted as the card's `(fix)` commit before the card's own commit, or refuse to go on while its edits are uncommitted.
- **G2 (#485):** carry the skew class through Weaver's batch stop, so a stencil or config skew in a batch is classed `build-skew` and the stop no longer carries the generic re-step way forward.

**Per change:**
- **C1** (`contracts/stencils/gatefix/gatefix-body-card.md`, commit 5c57509): the fixer commits its edits outside the fork's uncommitted diff as `fix:` commits and leaves edits to card files uncommitted. Traces to G1, the commit branch.
- **C2** (commit a7a6daf, a one-line rewording of the C1 rule): forced by C1.
- **C3** (`contracts/stencils/webster/webster-fragment-card-fixer.md`): the implementer reads the fixer's commits. Forced by C1, since the fragment's old line saying the fixer's edits are uncommitted went stale.
- **C4** (`internal/gatecli/detachfixer.go` `uncommittedOutsideCardWork` and the check in `fixAndRerun`, the `gatecli/doc.go` lines, the two `cardfixer_test.go` rows): traces to G1, the refuse branch.
- **C5** (`internal/weaverengine/skew.go` `stopOn`/`ErrBuildSkew`, the seven `stopOn` call sites in `run.go`, the `run.go` header and Run doc, `weaverengine/doc.go`, the `run_test.go` subtest): traces to G2.
- **C6** (`internal/shedadapters/weaver.go` pass-through of `ErrBuildSkew` as the call's error, the `shedadapters/doc.go` lines, the `weaver_test.go` subtest): traces to G2.
- No hunk traces to neither goal point. No unrequested scope.

**Per decision:**
- **G1:** built by C1, C3, C4 and C2. Partly: one fixer return path is unchecked (finding 1).
- **G2:** built by C5 and C6. Every error return of `Run` and `finishRun` that the diff routes through `stopOn` reaches the skew check. The skew sources are `GateConfig` (`run.go:419`, `strand.go:112`, `verify.go:180`), the batch template read (`render.go:143`), `parentdirective.Ask` and the verify fixer's `gatefixer.RenderPrompt`. All of them feed those error returns. The skew's stop carries only its own way forward, since `stopReason` is skipped for it. Weaver's own config is loaded in the CLI wiring (`loomcli/wiring.go:783`), outside the producer call and outside any batch, so it is not a batch stop.

**Findings**

1. **MEDIUM · scope · `internal/gatecli/detachfixer.go:169-209` (`settleLiveFixer`)**
   - Summary: G1's "after the cold fixer returns … refuse to go on while its edits are uncommitted" is built only in `fixAndRerun`. On the other path where a cold fixer returns, a later call waits on an earlier run's live fixer in `settleLiveFixer`, marks it terminal and runs the gate. No dirty-path comparison runs there.
   - Effect: an edit that fixer left uncommitted outside the card's work passes a green gate unseen and reaches the card's commit. That is the defect #487 describes.
   - Evidence: `detachfixer.go:188-193` returns after `markTerminal` with no tree comparison. `detachfixer.go:259-277` is the only site of `uncommittedOutsideCardWork`.
   - Fix: run the same before/after comparison when `settleLiveFixer` settles a live fixer. The before set is the earlier run's recorded tree, not this run's. Alternatively, record why this path needs no check.

2. **No finding (noted for the handler) · `contracts/stencils/gatefix/gatefix-body-card.md:26-27`**
   - The goal names the commit as "the card's `(fix)` commit". The diff has the fixer commit with a `fix: &lt;summary&gt;` subject instead.
   - The goal offers "or refuse to go on" as an equal alternative, and C4 builds that branch. The change description states the subject choice as a design decision, not as a parent correction. So no scope gap and no unrecorded-correction finding.

**Tool calls**
1. `run.go:575-640` and a grep of `weaverengine` for config and stencil reads: to confirm every skew source in a batch reaches an error return that the diff routes through `stopOn`. The manifest did not cover the settle path or `strand.go`/`verify.go`.
2. A grep for callers of `weaverengine.LoadConfig` and `weaverengine.Run`: to check whether Weaver's own config skew falls inside a batch stop. The manifest did not cover the wiring.

No throwaway repository was created.
