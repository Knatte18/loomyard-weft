---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed PATTERN-leaf-packages bullet is over the gate's 280-character cap on a rule text and cites internal/langtable without its (new) mark, so the bullet is shortened and marked; the reason and langtable's own imports stay in the Constraints line and D1."
  - id: F2
    disposition: fixed-differently
    reason: "The fix key put the package time budget, the Go module reads and the card tiers under the gate extras go kind, but the code reaches none of them through gate extras: cardtiers.go is called from the go-packages scope branch (internal/gatecli/scope.go:301), goModuleOf from the go-overlay red-first (internal/gatecli/redfirst.go:175-176), and modulePathOf and owningPackageDir run in every hub (internal/gatecli/budget.go:338, internal/gatecli/failurereport.go:104). So cardtiers.go joins the go-packages scope kind, gomodule.go the go-overlay red-first kind, budget.go's owningPackageDir and holdsGoFile get a D5 reading of the go-packages rows' extensions, and modulePathOf joins the out-of-scope go.mod reads beside verify.go and verifygate.go. The plan kind widening and the D6 statement were made as proposed."
---

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- **F1** (fixed differently): D3's last paragraph now says the shell guard reads the embedded table through a new admission of `internal/langtable` in its PATTERN-leaf-packages entry, not through `internal/gateslot`.
  A Constraints line names PATTERN-leaf-packages and that admission.
  `## PATTERN changes` gains the `PATTERN-leaf-packages` bullet.
  The gate refused the review's wording as over the 280-character cap of a rule text and for citing `internal/langtable` without its new-path mark,
  so the bullet now reads: `internal/shellguard` imports only the standard library, `internal/agentname`, `internal/gateslot` and `internal/langtable` (new), admitted for the rows' shell guard extensions.
  The rest of the reason, and that `internal/langtable` imports only the standard library and the YAML library, stays in the Constraints line and D1.
  The self-check added one more change: the D5 acceptance criterion now also lets the shell guard's import allowlist (`internal/shellguard/rows_test.go`) gain `internal/langtable`.
- **F2** (fixed differently):
  - D3's plan kind `go` also covers the files the review listed: `nestedmodules.go`, `verifypackage.go`, `exportname.go` and `targetdirs.go` in planparser, and planglyph's reference checks.
  - D3's scope kind `go-packages` covers `internal/gatecli/cardtiers.go`, and the red-first kind `go-overlay` covers `internal/gatecli/gomodule.go`.
  - A new D5 bullet has the budget's `owningPackageDir` and `holdsGoFile` read the source extensions of the go-packages rows.
  - Scope's out-of-scope Go tooling adds `modulePathOf` in `internal/gatecli/tierrun.go` to the go.mod reads.
  - D6 now says every non-test file that holds such a literal either sits in the exempt set or is a site D5 gives a reading.
  - Before the self-check, these files sat under the gate extras kind, as the review proposed. The self-check showed the code doesn't support that, so they moved (see the frontmatter reason).
  - The review's unverified fact was checked: a grep of non-test Go files under `internal/` and `cmd/` for every scanned literal found no file outside these lists. Every other hit is a named kind (`only.go`, `redfirst.go`, `redfirstdotnet.go`, `dotnetscope.go`, the farm dependency files), a Scope plan language table (`reviewclass.go`, `validate.go`, `languagemismatch.go`), a Scope site, or exempt.

## Self-check

- fix-consistency, MEDIUM: the "keeps running where it runs today" sentence gave a kind two meanings. Fixed: the sentence is gone and the files sit under the kinds whose code reaches them.
- fix-consistency, LOW: D6's three-way list left out `internal/testkit/`. Fixed: the sentence now says "in that exempt set or a site D5 gives a reading".
- fix-proposal, MEDIUM: gate extras doesn't reach the budget, module reads or card tiers. Fixed as the lens proposed: scope `go-packages`, red-first `go-overlay`, a D5 reading for `owningPackageDir`, and `modulePathOf` as a go.mod read of the Go tooling.
- fix-claims, MEDIUM: the same finding as fix-proposal, merged and fixed by the same change.
- fix-way-forward, MEDIUM: the D5 acceptance criterion forbade the change to the shell guard's import-allowlist test. Fixed: the criterion's exception names that allowlist.

## Disputed

None.

## Deferred

None.

## Rulings

None.
