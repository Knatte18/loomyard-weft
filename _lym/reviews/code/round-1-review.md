---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomshed/aheadscope.go#AheadSnapshotDirs
    summary: Three new stops on an unreadable snapshot name no way forward and no test reaches them, against PATTERN-refusal-way-forward and the record's Constraints bullet naming an unreadable snapshot.
    fix: "In internal/loomshed/aheadscope.go, end each of the three errors with a trailing `way forward:` clause in the form contracts/specs/refusal-spec.md defines. The three errors are the plan-ahead record read in AheadSnapshotDirs (\"read the plan-ahead record\"), the snapshotSlugs listing error in AheadSnapshotDirs, and the non-not-exist os.ReadDir error in aheadScope (\"list the snapshot plan in %s\"). For the two snapshot-listing errors, name the same goto the parse error names: `lym loom goto --to Ahead-Check`, then `lym loom resume`; aheadCheck.startOver removes the snapshots and takes them again. For the record read, name the record's path, loomengine.PlanAheadRecordAt(anchorPath), and say to repair it so it parses before that goto, since startOver reads the same record first. Then add rows to TestValidatePlan_AheadSnapshotRead in internal/loomshed/aheadscope_test.go that reach each error without permkit and assert its way-forward text: a record file holding invalid JSON; a regular file at loomengine.AheadSnapshotsAt(anchorPath) in place of the directory; and a regular file at a snapshot's loomengine.AheadSnapshotPlanDir path. Unverified: that os.ReadDir on a regular file returns an error other than fs.ErrNotExist on every platform the gate runs on; on Linux it returns ENOTDIR."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomshed/partcheck.go#checkPartPlan
    summary: The split-plan part gate never sets plan.Ahead, so on a plan-ahead run with tapestry.plan.split on every part card naming what a dependency creates fails path-missing or glyph-not-found; the Goal's plan-gate bullet has no split exception, and the change description's Design decisions bullet admits the gap.
    fix: "Give checkPartPlan an anchorPath parameter. Both callers, ValidatePart and NewPartPlanGate in internal/loomshed/partcheck.go, already hold one. Before index.ValidateFormat, do what ValidatePlan does: when !pc.SkipAheadSnapshots, call aheadScope(anchorPath), return its error, and set plan.Ahead to the scope. Add a row to TestValidatePlan_AheadSnapshots, or a sibling test, that seeds a parts file and a part plan whose card edits aheadCreated, and asserts ValidatePart reports no path-missing while the record is unmerged. Drop the sentence in _lym/landing/summary.md's Design decisions that says the split-plan part gate does not read the snapshots. Unverified: which partsparser fixture helper the loomshed tests already use to write a parts file."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomshed/aheadscope_test.go#TestValidatePlan_AheadSnapshots
    summary: "The D4 acceptance criterion, a card that edits a glyph a snapshot plan creates through the plan gate before and after the merged mark (Tier1), has no gate-level test: the gate test uses a file path in a language: none plan, where resolvePass returns at once, and the glyph exemption is tested only with a hand-set plan.Ahead."
    fix: "Add a tier-1 test in internal/loomshed beside TestValidatePlan_AheadSnapshots. Its current plan is a Go plan with one Edit card targeting a member glyph such as `sub#Gadget`, and its snapshot plan is a Go plan whose Create card declares `plan:sub#Gadget`. Run ValidatePlan through a real quarry-backed index over a fixture tree that holds `sub` without Gadget. Assert no glyph-not-found for `sub#Gadget` while the record is unmerged; glyph-not-found once the record is marked merged; and none once it is merged and the tree declares Gadget. Unverified: which quarry fixture helper a loomshed test can use; planglyph's own tests use writeFixtureRepo and writePlanFixture, which are package-internal to planglyph."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/planglyph/handle.go#renameDeclSource
    summary: "A Rename pair whose Old side names a member a snapshot plan creates still fails the glyph resolve pass with blocking rename-old-unresolved: CanonicalizeHandles derives the new declaration from the Old side's found answer before the ahead exclusion runs, and D4 says such a ref passes the glyph resolve pass."
    fix: "Choose one. (a) Accept the gap: state in contracts/specs/loom-plan-checks-spec.md under the glyph-not-found entry, and in contracts/stencils/loom/loom-fragment-plan-ahead.md, that a Rename whose Old side a dependency's snapshot plan creates is not admitted while the record is unmerged, and that a card renames such a symbol only after the merge. (b) Build it: when plan.Ahead.Creates(oldRef) holds, have renameDeclSource derive the new declaration from the snapshot plan's own Create declaration for that member instead of from quarry, which needs the snapshot plans' declarations carried in planparser.AheadScope."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/gates.go#ValidatePlan
    summary: With pc.SkipAheadSnapshots set, ValidatePlan leaves any Ahead scope already on the caller's plan in place, so the switch the Goal's Exports line names does not set the exemption aside for a plan validated twice.
    fix: In ValidatePlan's prologue, set plan.Ahead to nil when pc.SkipAheadSnapshots is true, and add a row to TestValidatePlan_AheadSnapshots that validates one parsed plan without the skip and then with it and expects path-missing on the second call.
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomshed/aheadscope_test.go#TestValidatePlan_AheadSnapshotRead
    summary: The fs.ErrNotExist branch of aheadScope, a snapshot directory with no plan subdirectory, has no test row, because seedAheadRun always creates the plan directory.
    fix: In TestValidatePlan_AheadSnapshotRead, add a row that removes the snapshot's loomengine.AheadSnapshotPlanDir directory by its literal path after seedAheadRun, or seeds the snapshot directory without it, and asserts path-missing for aheadCreated with no error.
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/wiring.go:1157
    summary: No test reaches the Plan-Write table wiring that passes AheadSnapshotDirs into PlanTable, so passing nil or a wrong anchor there fails nothing; this is the one line that delivers the snapshot directories to Plan-Write.
    fix: "In internal/loomcli/wiring_test.go, beside the existing c.env.PlanTable() calls, add a case that writes an unmerged plan-ahead record and one snapshot directory under the test worktree's anchor, builds the Plan-Write table, renders the lead prompt, and asserts it holds the snapshot directory's bullet. Unverified: how that test's env exposes the anchor path."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomengine/plan_test.go#TestPlanTable
    summary: "The new subtest asserts two static sentences of loom-fragment-plan-ahead.md (\"design context your plan builds on, never as scope\" and \"never by the dependency's `plan:` handle\"), a test-economy finding on stencil prose."
    fix: "In the subtest \"the snapshot directories reach the lead prompt as design context, and none render nothing\", drop the two prose phrases from the phrase list and keep the snapshot-directory bullet and the leftover-marker check. Unverified: that the subtest still fails once the fragment stops rendering, which the bullet assertion should keep."
---

### [BLOCKING] Unreadable-snapshot stops name no way forward

**Location:** `internal/loomshed/aheadscope.go:28-31`, `:36-39` and `:62-64`

**Issue:** The record's PATTERN-refusal-way-forward bullet names "an unreadable snapshot" as a new stop that must name its way forward and be reached by a test.
`AheadSnapshotDirs` returns the record-read error and the `snapshotSlugs` listing error bare, and `aheadScope` returns a non-not-exist `os.ReadDir` error bare.
They surface through the Plan-Write table build (`internal/loomcli/wiring.go:1157`), `NewPlanGate`, `NewLensReviewPlanGate` and `lym loom validate-plan`.
Only the parse error carries `lym loom goto --to Ahead-Check`, and only it is tested.

### [MEDIUM] The split-plan part gate does not read the snapshots

**Location:** `internal/loomshed/partcheck.go:105`

**Issue:** `checkPartPlan` sets `plan.Part` and calls `index.ValidateFormat` with `plan.Ahead` nil.
With `tapestry.plan.split` on, the part rows stand in for Plan-Write (`contracts/recipes/jacquard-recipe.yaml:19-21`).
So a plan-ahead run that splits its plan fails every part card naming what a dependency creates, which is the failure D4's rationale names.
The board entry's Delivers line asks for the plan gate to admit such refs, with no split exception.

### [MEDIUM] No gate-level test of a member glyph a snapshot plan creates

**Location:** `internal/loomshed/aheadscope_test.go:147`

**Issue:** `oneGroupPlan` builds a `language: none` plan, so `resolvePass` returns before any glyph check, and only `path-missing` on a file path is driven through `ValidatePlan`.
The acceptance criterion asks for a card that edits a glyph, at Tier1, before and after the merged mark.
`TestValidateFormat_AheadScope` sets `plan.Ahead` by hand, so nothing checks that a Go snapshot plan's `plan:<unit>#<Member>` Create admits the current card's `<unit>#<Member>`.

### [MEDIUM] A Rename Old side a dependency creates still fails the resolve pass

**Location:** `internal/planglyph/handle.go:97`

**Issue:** `resolvePass` runs `CanonicalizeHandles` (`internal/planglyph/planglyph.go:331`) before its ahead exclusion at `:389-392`.
`renameDeclSource` reports blocking `rename-old-unresolved` for an Old side that does not resolve found, which a symbol the dependency has not built never does.
D4 says a ref a snapshot plan creates passes the glyph resolve pass.
Deriving the declaration needs a source quarry cannot give before the merge, so the fix is a choice between accepting and stating the gap or building the derivation from the snapshot plan.

### [LOW] SkipAheadSnapshots leaves a stale scope in place

**Location:** `internal/loomshed/gates.go:272-278`

**Issue:** The skip branch does not touch `plan.Ahead`, so a plan validated once without the skip keeps its exemption on a second call with it.
Today's callers parse a fresh plan each time, so nothing breaks yet.

### [LOW] No test of a snapshot with no plan directory

**Location:** `internal/loomshed/aheadscope.go:59`

**Issue:** `seedAheadRun` always creates the snapshot's plan directory, so only the empty-directory half of the skip condition is driven.

### [LOW] The Plan-Write wiring of the snapshot directories is untested

**Location:** `internal/loomcli/wiring.go:1157`

**Issue:** `TestPlanTable` passes the directories in by hand; no test builds the Plan-Write table through the loom wiring with a plan-ahead record present.

### [LOW] Assertions on static stencil prose

**Location:** `internal/loomengine/plan_test.go`, the new snapshot subtest

**Issue:** Two of its three phrases are fixed sentences of the fragment; the rubric's test-economy rule counts a new assertion on static stencil prose as a finding.

## Rejected

- code-tests F3, the empty-snapshot prompt keeping its earlier bytes: the prompt is text an agent reads and no code relies on its layout; `aheadSnapshotsBlock` returns `""` for no directories and the marker sits on the line that was blank, so the bytes hold by construction.
- code-tests F6, table rows run inline without `t.Run`: the neighbouring `TestValidateFormat_PartScope` in `internal/planglyph/planglyph_test.go` uses the same inline loop, so the new tests follow the repository's own convention; the cited rule is a reviewer skill, not a repository rule.
- code-correctness F3 is the same defect as code-affected-set finding 1 and is merged into F1, at BLOCKING because the record lists it under a PATTERN constraint.

## Focus departures

- "Ref matching: … Do spellings agree between a snapshot plan (its own alphabet, language and plan root, `plan:` handles, file-rename pairs, non-Go and `language: none` plans) and the refs the current plan carries before and after canonicalization?"
  Go and `none` plans, `plan:` handles and plan roots were driven: `normalizeCardPath` joins `root:` at parse, so both plans' paths are worktree-relative.
  A C# snapshot plan against a Go current plan, or the reverse, was not driven, and no finding is raised on it.
