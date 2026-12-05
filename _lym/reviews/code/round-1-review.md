---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:19
    summary: The gate-site list the Goal asks for leaves out the jacquard sites Webster's final gate, Webster-Burler-Fix's round gate and Harden-Burler-Fix's no-carry gate
    fix: "In the section `## Where a gate runs, and whether its tree can equal one already gated` of `_lym/landing/summary.md`, add one bullet per missing site, in the same shape as the others. (1) **Webster's end gate** (`final`) and **Webster-Burler-Fix's round gate** (`round`), in the task worktree: state whether their tree can equal one already gated, for example that a round gate after a fixer made no commit stands on a tree an earlier call passed there, and that the worktree and hub records cover it through `lym gate test`. (2) **Harden-Burler-Fix** (`harden-burler-fix`): its call passes `--no-carry` (`internal/loomcli/hardenwiring.go:249`), so it never reuses a pass, by design."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/scopekind.go:23
    summary: The scopeCall.green field comment still calls it the worktree's green record, though openGreen now joins the hub record's entries for HEAD's tree
    fix: "In `internal/gatecli/scopekind.go`, replace the comment above `green *greenRun` with `// green is the call's green record: the worktree's, joined in a hub by the hub record's entries for HEAD's tree; nil for a dirty worktree.`"
---

The diff makes the change the Goal asks for.
Every gate site in darn, jacquard and a beam's landing reaches `lym gate test` through `verifytree.Verify`, so `runTest` gives each of them the hub record.
The exceptions are Harden-Burler-Fix and the red-first .NET checkout, which pass `--no-carry` and so never carry.
Hub entries come only from `recordPass`, which always sets `RanOnTree`, so `exactTreeOnly` holds for Finalize.
`noReuse` turns reuse off before the record is consulted.
`with` keeps the old worktree join and prune.
Hub writes are serialised under the record's lock, and `withOnHub` keeps the tree just written, since its `Written` is the newest on the machine's clock.

### [LOW] The gate-site list leaves out some jacquard sites

**Location:** `_lym/landing/summary.md:19`

**Issue:** The Goal asks the task to list every place in darn, jacquard and a beam's landing that runs a gate, with a verdict per place.
The list covers the writer, Code-Review's fixer, Weaver's card, batch and plan-level verify gates, Parent-Align, Finalize, the batch chain gate and the beam landing.
It omits Webster's `final` gate and Webster-Burler-Fix's `round` gate (`pattern/PATTERN-gate-slot.md:96-117`), which jacquard runs when Webster implements it.
It also omits Harden-Burler-Fix, whose `--no-carry` call never reuses a pass.
The code covers the omitted sites, since each reaches `lym gate test`, so only the stated list is short.

### [LOW] scopeCall.green's comment is stale

**Location:** `internal/gatecli/scopekind.go:23`

**Issue:** The comment reads "green is the worktree's green record".
The `greenRun` that `openGreen` returns now also holds the hub record's entries for HEAD's tree (`internal/gatecli/green.go:434-439`), and `diffBaseGroups` reads it through this field.

## Rejected

- Reuse across gate keys (code-scope's F1). The worktree record already keyed passes by tier fingerprint, module, args and held tests before this diff. The Goal's guarantee, that any change of the tree or the tiers still runs the gate, holds through the fingerprint and the tree filter. `reuse: false` and Finalize's exact-tree rule still apply to hub entries. The change description states the choice. No change the diff makes widens it beyond what the Goal licenses.
- The hub gate directory is still built by hand in `internal/gatecli/report.go:163` and `internal/cleanupcli/segments.go:144` (code-affected-set's finding 2). Both are untouched code that predates the diff, and the diff leaves them correct. Moving them onto `hubgeom.GateDir` is a refactor outside this task's scope.
