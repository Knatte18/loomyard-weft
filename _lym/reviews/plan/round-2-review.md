---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "Card 6's Intent under The verb now states that serveopen.go's header comment names lym board open alone, so the removedVerbs scan finds no `lym board serve` there."
  - id: F2
    status: resolved
    answer: "The listed added entry 'Added after Discussion (parent, 2026-12-15): internal/hubboard holds a hub's board-config wiring' licenses the package; cards 2, 3 and 6 stand as written."
  - id: F3
    status: resolved
    answer: "Card 2 now types the two files as a Move group and creates only Config and doc.go; the overlay baseline reports no blocking finding on card 2."
  - id: F4
    status: resolved
    answer: "Card 10's Intent now names the outcome for a live slug with no branch, usage directory or run record, and card 11's Intent says its RunCost has no rows."
  - id: F5
    status: resolved
    answer: "Card 11's Intent leaves a live slug whose tag is in the window out of Live, and its TestComputeCostPerRun description holds that case."
  - id: F6
    status: resolved
    answer: "Card 5's Intent gives refuseLayout the dev directory and names the dev directory's layouts file in dev mode."
  - id: F7
    status: resolved
    answer: "Card 12's cost-live passage gives each bar a title holding the run and its known cost, and TestCostPanels checks bar titles."
  - id: F8
    status: resolved
    answer: "Card 6's Intent says refuseBoardVerb's nil-location text names why the refusal stands now."
findings:
  - id: F9
    severity: BLOCKING
    class: consistency
    location: _lym/plan/06-retire-board-server.md:53
    summary: "Card 6 still holds the Move group for internal/boardserve/owneronly_windows_test.go, so the arbiter's amendment 'Card 6 (06-retire-board-server) names the moved test as a Delete and a Create' is not carried"
    fix: "In _lym/plan/06-retire-board-server.md, delete the **Move:** group with its one entry. Add `internal/boardserve/owneronly_windows_test.go` to the **Delete:** list, after `internal/boardserve/write.go` or beside the other boardserve files. Add a **Create:** group holding `internal/hubview/owneronly_windows_test.go`. Keep the prose about git mv and every other group as written. Also add one Intent line under The removal naming `internal/hubview/owneronly_windows_test.go` as `tier0`, since its one test, TestHardenFileGrantsOnlyTheOwner, opens with tiergate.Require(t, 0) and the test-tier-unstated check refuses a Create of a test file whose Intent states no tier. Checked with lym loom validate-plan --overlay: the baseline reports blocking path-missing and glyph-not-found on the Move entry; with the amendment and the tier line the overlay reports one blocking finding, create-already-exists on `internal/hubview/owneronly_windows_test.go`, because the landed commits already hold that file in the tree. No other shape of the amendment's Create is admitted. When the fixer sees create-already-exists still block after applying the amendment, it defers that one check by name, since the amendment is the arbiter's ruling and the check reads a tree the move already changed."
---

### [BLOCKING] Card 6 does not carry the arbiter's amendment

**Location:** `_lym/plan/06-retire-board-server.md:53`

**Issue:** The decision record's entry `Added after Discussion (arbiter, 2026-12-15): Card 6 (06-retire-board-server) names the moved test as a Delete and a Create` amends the plan.
It asks card 6 to replace its `**Move:**` group with a `**Delete:**` entry for `internal/boardserve/owneronly_windows_test.go` and a `**Create:**` group for `internal/hubview/owneronly_windows_test.go`.
Card 6 still lists `internal/boardserve/owneronly_windows_test.go` under `**Move:**` and has no `**Create:**` group, and its `**Delete:**` list omits the file.
The batch of card 6 is in flight, so the card is editable.
The amendment's reason is concrete: a Move entry counts as a non-Delete target in `internal/boardserve`, so the card gate keeps testing a package the card deletes.
`lym loom validate-plan --overlay` with `{}` also reports the Move entry as blocking, through `path-missing` and `glyph-not-found`, since the old path is gone from disk.

All eight prior findings are settled in the plan: F1 and F3 to F8 by edits to cards 6, 2, 10, 11, 5, 12, and F2 by the parent's added entry.
