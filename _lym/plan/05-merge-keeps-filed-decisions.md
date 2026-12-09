# Card 5 — merge-keeps-filed-decisions

**Create:**
- `plan:internal/boardengine#Board.mergeKeepsFiledDecisions` -> `func (b *Board) mergeKeepsFiledDecisions(store *Store, removeSlugs []string, upsert map[string]any) error`
- `plan:internal/boardengine#TestMergeKeepsEveryFiledDecision` -> `func TestMergeKeepsEveryFiledDecision(t *testing.T)`

**Edit:**
- `internal/boardengine#Board.MergeTasks`

**Extends:**
- `internal/boardengine/doc.go`

**Prosa:**
- `docs/research/raddle/raddle-stencil-tune.md`
- `docs/research/README.md`

**Uses:**
- `internal/discussionparser#DecisionIDs`
- `internal/boardengine#ReadRaddleStore`
- `internal/boardengine#newRaddleTestBoard`
- `internal/boardengine#startRaddleRun`
- `internal/boardengine#raddlePart`
- `internal/boardengine#Board.FileRaddle`
- `internal/boardengine#Board.StoreDecisionRecord`

**Intent:**
Refuse a `lym board merge` of filed parts that would leave a decision id of their Sketch in no filed part's record.
This is `self-healing-runs`'s fault: three parts merged after filing, and their decisions reached no record.
`lym board merge` reaches the engine only through `Board.MergeTasks`, so the check goes there.

`Board.MergeTasks` calls `b.mergeKeepsFiledDecisions(store, removeSlugs, upsert)` inside its write section, before `store.MergeTasks`, and returns its error with nothing written.
The method lives in `merge.go`.

`mergeKeepsFiledDecisions`:
- It reads the raddle store with `ReadRaddleStore(b.boardPath)`.
- The kept slug is `upsert["slug"]` when it is a string.
  A missing or non-string slug is left to `store.MergeTasks`, which refuses it.
- A removed part is a slug of `removeSlugs` other than the kept slug that the store lists among a Sketch's `Filed`, other than the store's `Project`.
  It must be on the board, open and discussed.
  A done part's decisions are built, so it is exempt.
- For each removed part its record is the file `DecisionFileName(slug)` in the board directory.
  Its ids are read with `discussionparser.DecisionIDs`, the decision record's sole parser.
- The survivors of that Sketch are its other `Filed` slugs, the project and the removed slugs left out, that stand on the board and are discussed.
  The kept slug is a survivor too, whether filed or not, once it is on the board with a record.
  Their records' ids are the ids the merge keeps.
- Each removed id that no survivor's record holds is lost.
  Lost ids refuse the merge, naming the Sketch, the ids and the removed parts that hold them.
  The way forward: fold those decisions into the kept entry's record, as `lym board get '{"slug":"<kept>"}' --record` prints it, and store it with `lym board upsert '{"slug":"<kept>"}' --record-file <record.md>`, then merge again.
- A record file that is absent gives no ids; any other read error is returned.

The input that reaches the refusal: `lym board merge '{"remove_slugs":["plan-b"],"upsert":{"slug":"plan-a"}}'`.
Here `plan-b` is an open, discussed part the store lists as filed by `plan`, and its record holds `D2`.
Neither `plan-a`'s record nor another filed sibling's holds `D2`.
Every other merge, of entries no raddle run filed, of done parts, or keeping every id, writes as today.
`boardengine` now imports `internal/discussionparser`, which imports only the standard library, so no cycle forms.

`TestMergeKeepsEveryFiledDecision` (tier0) files the Sketch `plan` through `startRaddleRun` and `FileRaddle` with parts `plan-a`, record holding `D1`, and `plan-b`, record holding `D2`.
It builds them from `raddlePart` with those records.
It asserts that merging `plan-b` into `plan-a` is refused naming `D2` and `--record-file`, and that both entries are still on the board.
It then stores a record holding `D1` and `D2` on `plan-a` and asserts the same merge passes and removes `plan-b`.
Merging entries no raddle run filed is already covered by `TestMergeTasks` and the board CLI's merge cases, which keep passing.
The test adds about 0.2 seconds to one tier0 run.

`boardengine/doc.go` gains, beside its sentence on a merge that removes a project, a sentence on this refusal.

The study acts on its `### Mechanical checks` list with this plan, so its records follow:
- The preamble of `docs/research/raddle/raddle-stencil-tune.md` keeps `status: acted-on`.
  Its `outcome` adds that the mechanical checks are built: the proposal checks `bullet-cut-short`, `cost-line-size`, `darn-too-large`, `depends-landed` and `depends-missing`, and the board-merge refusal.
  The board-slug check was built before, as `slug-invalid`.
- The `Outcome:` line of its entry in `docs/research/README.md` says the same.

**ImpactSummary:** `Board.MergeTasks` refuses, before any write, a merge that removes an open filed part whose decision ids no surviving record of its Sketch holds; every other merge is unchanged; two research records note the checks are built.
