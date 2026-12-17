```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism on one concrete case against the tree and checked the end state against the decision's stated purpose.

**Walkthrough list**
- **D1** (case: B changes the callers of `settledGuard`/`finalizeGuard`): not met. `aheadawait_integration_test.go:285` calls `guardCLI.settledGuard()`, and that file belongs to F under D7. So "callers of the two guards" puts the same file in both B and F.
- **D2** (case: `TestAwait_AheadAwaitParksMergesAndSettlesOverARealHub` run alone): met only if A wires the cleanup into each copy site. No such cleanup exists that "every hub copy goes through". Copies are made by direct `hubforge.CopyRegistered`/`CopyHub` calls in each family file, for example `aheadawait_integration_test.go:88`. The existing cleanup does cover the copy's `_bolt`, since hubforge copies into `tb.TempDir()` (`internal/hubforge/hub.go:167`), and it kills pushers at once (`smoke_helpers_test.go:428-445`).
- **D3** (case: the guards move "as functions over the facts the guards read" into loomcore): not met.
  - The step's inputs aren't plain facts. The settled-segment arm reads lazily and mid-decision (`settledguard.go:49-73`).
  - Its output text belongs to landingshed (`landingshed.DirtyParentRefusal`), which loomcore can't import.
  - No queue test reaches the guards, so the move cuts no queue git calls.
- **D3** (case: queue subtests dropped): the end state can reach the purpose. The queue tests enter through `landingshed.NewFinalize` and a `finalize(` helper, so the queue rules are landingshed's, as D3 says.
- **D4** (case: drop the dropped/unrecorded/owned-elsewhere tests, keep two flows): reaches the purpose. I found nothing.
- **D5 + D9** (case: keep one step per seam kind, entered as D9 says): not met. Today's kept steps enter through methods that are none of D9's three entries: `c.arm(`, `c.startPusher(`, `c.verifySource(`, `c.wireTreeScope(`.
- **D6** (case: E drops steps of `decisionreplace_test.go`/`recordhistory_test.go`, cuts records to ≤700): not met.
  - Both files are tier0 and git-free, so dropping their steps cuts nothing.
  - The records bar's pattern also selects tests in files E doesn't own: `arrasrecord_integration_test.go`, `bootstrapheal_integration_test.go`, `stencilpins_integration_test.go`.
  - "Path classification" is already loomcore's: `subjects.go:55` calls `loomcore.ClassifySubjectPath`.
- **D7** (case: pusher tests, bar ≤723): no cut is required. The bar equals today's measured 723 (Constraints). The bar's pattern also selects `TestWaitForFixtureProcessesToExit_…` in `fixtureprocesses_integration_linux_test.go`, which F doesn't own.
- **D8** (case: landingdeps' upstream read): met. `UpstreamSHA` and `Upstream` are go-git (`gitrepo/blobread.go:458`, `refreads.go:106`).
- **D10** (case: summed bars 11,668 against the tier1 target of 10,000): needs about 1,668 of template overlap. Today's overlap is 1,933 (21,309 − 19,376), and folding templates raises it. Plausible; no finding.
- **D11**: Review only; the mechanism has nothing to execute.

**Findings**

1. **BLOCKING · design · `decision-record.md` D3** — Moving the two guards "as functions over the facts the guards read" changes verb behaviour.
   - `settledSegmentGuard` reads `shedadapters.SettleLive`, the amendment record and the history only on the branches that need them (`settledguard.go:49-73`). `finalizeDirtGuard` reads `parentDirt` only for the Finalize target, and logs and admits on a read error (`finalizeguard.go:23-35`).
   - A pure function over facts read up front turns an unrelated target's read error into a refusal. That breaks Scope's "keeps every verb's behaviour".
   - The refusal text is `landingshed.DirtyParentRefusal` (`landingshed/finalize_dirtyparent.go:48`), which loomcore can't call under its stdlib-only rule (`internal/loomcore/doc.go`). Moving the refusal would mean copying landingshed's text.
   - Both guards are already tier0-tested over injected seams (`finalizeguard_test.go:20`, `settledguard_test.go:20`), and no `finalize_queue_*` test reaches them. So the move doesn't serve D3's purpose of cutting the queue family's git cost.
2. **MEDIUM · consistency · `decision-record.md` D3/D1** — B's file list, "the callers of the two guards", includes `aheadawait_integration_test.go:285` (`guardCLI.settledGuard()`), which D7 gives to F. Two parallel tasks then change one file, against D1.
3. **MEDIUM · design · `decision-record.md` D6 / Acceptance criteria D6** — E's named test files `decisionreplace_test.go` and `recordhistory_test.go` are tier0 with no hubforge, gitkit, fabricengine or gitrepo use (grep count 0). Dropping their steps can't cut git calls. The records bar's `-run` pattern also selects `TestDecisionAdd_ArrasRun…` (`arrasrecord_integration_test.go:81`) and `TestSeedAndCommitBootstrap_…` (`bootstrapheal_integration_test.go:23`, `stencilpins_integration_test.go:27`), which are in no task's files. E can't move those tests toward the ≤700 bar.
4. **MEDIUM · design · `decision-record.md` D9 / D5** — The kept reads and wiring steps enter today through `c.arm(`, `c.startPusher(`, `c.verifySource(` and `c.wireTreeScope(`. D9 admits only a cobra verb, an exported function or a deps constructor, and these are none of them. D5's "entered as D9 says" leaves those steps unplaceable: rewrite them, drop them, or count them as constructors.
5. **LOW · consistency · `decision-record.md` D6** — "The path classification the history reads apply" is already in loomcore (`subjects.go:55` `loomcore.ClassifySubjectPath`, plus `loomcore.PlanSubjectFiles` at `:91`). The move has no input.
6. **LOW · consistency · Acceptance criteria D7** — The pusher bar (≤723) equals today's measured 723, so F's cut is never measured against a lower figure. The bar's pattern also selects `TestWaitForFixtureProcessesToExit_…`, whose file F doesn't own and whose helper A changes under D2.
7. **LOW · consistency · `decision-record.md` D2** — "The cleanup every hub copy goes through" names no existing path. Copies are made by direct hubforge calls at each family call site (`aheadawait_integration_test.go:88` and others), and Scope keeps hubforge out. The record should say A adds `waitForFixtureProcessesToExit` at each copy site, or through a package wrapper.

**Tool calls**
1. hubforge copy/TempDir lines, and the reads helper files with their callers: to check where a hub copy lives, and whether the readsfamily step files are shared with F.
2. Deps constructors in loomcli, and the calls the queue, reads and wiring family tests make: needed for the D9 and D5 entry walk.
3. loomcore uses in E's files, `decisionWay*` use sites, git use counts in E's tests, and `DirtyParentRefusal`: needed for the D6 and D3 walks.

I created no throwaway repositories.
