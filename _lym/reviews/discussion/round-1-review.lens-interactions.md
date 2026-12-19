```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked every pair of decisions that act on the same state, plus each criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D3 (core rows replace the `fakeGit` proofs): held.
- D1 × D7 (refusal words kept, core rows assert only kind and way-forward verb, a Review criterion reads the words): held.
- D1 × D2 last paragraph (already-pure functions stay in their packages): held.
- D2 × Scope Out (`planindex` delta stays, only the engine's reading of it moves) × D3 (`fakeIndex`/`fakeDelta` deleted): held. Real `planglyph.Delta` needs only real git and quarry. `internal/websterengine` is already listed in `treeSitterAllowedLinks`, so the engine's flows can drive the real index.
- D3 × D5/D6 (deleted fakes, real-git flows): held.
- D3 × D7 ("not deleted until a row or flow holds it" while `fakeGit` must go): held. D5's "a new git effect extends its family's flow" gives each orphaned rule a home, and the batch order in the plan-writer notes puts rows before deletions.
- D3 acceptance clause ("no tier0 test leaves the engine geometry's `Git` field nil") × D2 last paragraph and D6's tier0 cobra/wiring tables: **broken**, see F1.
- D4 × D6 (verify-parity test "stays" and the `verify` verb test folds onto the rig): held. Parity is tier1, not exempt, so it moves onto the rig and is kept.
- D4 (external `websterengine_test` rig) × internal tests using `export_test.go` aliases: held. Flows are external, and internal tier0 tests don't need the rig.
- D4 × D8 (cap measured after the cut, once the rig has absorbed the builders): held.
- D5/D6 flows × D9 cost (mid-run card gates rise past the tier2 baseline): held. D9 raises the baseline on any cost finding, and the current tier1 1936 against the tier2 baseline 1870 is inside the 0.2 margin.
- D9 "before" ordering × the plan-writer notes (core and engine rule moves come first): held. Production rule moves come before the before-run, but D1 keeps read count and order, so the git calls are unchanged.
- D9 × D11 (testtiming runs outside the gate and writes no `package_costs`): held.
- D10 entry text ("tested by broad flows over real git") × D2/D6 kept tier0 tests: held. The background is modelled on `PATTERN-loom-core.md`, which keeps hand-built tier0 tests.
- D11 × D7 (deleted tests on the report's Kept list; criterion "names no deleted test"): held if D11's run succeeds. Whether the run works is outside this lens.
- `PATTERN-test-only-code` × D3/D7: held. The aliases live in `export_test.go`.
- The `shedfake`/`envkit` API constraint × D2 and Scope Out: held.
- Criterion "one rig file, no other builder" × D6 verify fold and the kept scratch-repo tests: held.
- Criterion "no kept test's expected value changes" × D1 (words kept): held.

**Findings**

F1
- severity: MEDIUM
- class: consistency
- location: `_lym/discussion/decision-record.md`, D3's last sentence and the fifth acceptance criterion
- summary: The rule that no tier0 test leaves the geometry's `Git` field nil can't be met alongside D3, D2 and D6.
  - D3 deletes the only test `Git` implementation (`fakeGit`) and forbids writing another one. So no tier0 test can set `Git` to anything but nil.
  - D2 keeps the already-pure tier0 tests in place, and D6 folds the CLI's tier0 cobra and wiring tests into tables. Several of those tests build a `Geometry` with `Git` left nil today and never reach git.
  - As worded, the criterion forces deleting or promoting tests the other two decisions keep. The intended rule is presumably "no tier0 test reaches a git read".
- evidence:
  - `internal/websterengine/webstergeom_test.go:72` builds `Geometry{ScratchDir: …, VerifyDir: …}` with no `Git`, in a tier0 file.
  - `internal/websterengine/planbaseline_test.go:32` builds `Geometry{PlanDir: planDir, WebsterDir: t.TempDir()}` with no `Git`, tier0.
  - `archive_test.go`, `auditledger_test.go`, `contractevidence_test.go`, `merriambase_test.go`, `recordbatch_test.go`, `ownership_test.go` and `wiring_test.go` are also tier0 files with no `Git:` field.
  - `internal/websterengine/geometry.go`: the `Git` doc says "Nil means the real repository on disk, which is what every constructor leaves."
- fix: Reword D3 and the criterion to "no tier0 test reaches a `Git` read of the geometry". The proof is a tier0 run that spawns no git, which `PATTERN-test-speed`'s tier0 rules already require. Leave a nil `Git` allowed where no read happens.

**Tool calls**
1. Listed the tier0 test files that build a `Geometry` and counted their `Git:` fields: the manifest had no inventory of nil-`Git` tier0 tests.
2. Read `Geometry` literals in `webstergeom_test.go`, `planbaseline_test.go` and `wiring_test.go`, and `planglyph.NewSlottedIndex`/`Delta`: needed to confirm nil-`Git` use and what the real index needs once `fakeIndex` is gone.
3. Read `planglyph.Delta` and `cmd/lym/treesitterlink_integration_test.go`'s list: needed to check whether the engine's flows can link the real index.

No throwaway repositories were created.
