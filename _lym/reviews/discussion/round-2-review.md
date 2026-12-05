---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D3
    summary: D3 has the shell guard read the embedded table through internal/langtable, but PATTERN-leaf-packages closes internal/shellguard's imports to the standard library, internal/agentname and internal/gateslot, and the record declares no PATTERN-leaf-packages change
    fix: "In D3's last paragraph keep the farm server reading the embedded table through internal/langtable, and say that the shell guard does so too by a new admission in its leaf entry. Add under `## PATTERN changes` the bullet: `PATTERN-leaf-packages` — changes: `internal/shellguard` imports only the standard library, `internal/agentname`, `internal/gateslot` and `internal/langtable`; `internal/langtable` is admitted so the guard's source-file pattern takes its language part from every row's shell guard extensions, and it imports only the standard library and the YAML library. Add a Constraints line naming PATTERN-leaf-packages and that admission. The other route, having `internal/gateslot` re-export the rows' shell guard extensions, still needs the leaf entry's reason for the gateslot admission reworded, since today it admits gateslot for environment-variable names alone (pattern/PATTERN-leaf-packages.md:70-76); pick one and state it in D3."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    carries: F4
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 claims the scan passes on the tree this task leaves, but whole .go and go.mod literals sit in Go-only files that implement no kind D3 names and get no D5 reading: internal/gatecli/budget.go (package time budget), gomodule.go, tierrun.go modulePathOf, cardtiers.go; internal/planparser/nestedmodules.go, verifypackage.go, targetdirs.go, exportname.go; internal/planglyph/buildenv.go, callercoverage.go, deleteorder.go, typesload.go"
    fix: "In D3 widen the two Go kinds by what they cover, so D6's rule that a file implementing a kind is exempt reaches these files: the gate extras kind `go` also covers the package time budget over Go test packages (internal/gatecli/budget.go), the Go module reads (internal/gatecli/gomodule.go, modulePathOf in internal/gatecli/tierrun.go) and the card tiers' Go build-tag reads (internal/gatecli/cardtiers.go); the plan kind `go` also covers nested Go modules (internal/planparser/nestedmodules.go), the verify-package check (internal/planparser/verifypackage.go), the export-name and target-directory Go unit reads (internal/planparser/exportname.go, internal/planparser/targetdirs.go) and the reference checks of internal/planglyph (buildenv.go, callercoverage.go, deleteorder.go, typesload.go). State in D6 that every non-test file holding such a literal is either one of these kind implementations, a site D5 gives a reading, or the exempt Go tooling. Unverified: that no other file outside these lists holds a whole literal on the tree the plan is written against; the grep run this round (non-test Go files under internal/ and cmd/) found only these plus the already exempt or Scope files."
prior:
  - id: F1
    status: resolved
    answer: D2's Gate group defines the narrowing source as its own field and D5 says only the go row sets it, so no derivation from Files trusts a dotnet or python change.
  - id: F2
    status: resolved
    answer: D2 now holds two lists with their readers, matching sourceFilePattern (internal/shellguard/rows.go:311) and fixcap's names and extensions (internal/landingshed/fixcap.go:23-26); .fsproj and .vbproj join neither.
  - id: F3
    status: resolved
    answer: Scope names computeOverlap's Go package overlap and D5 keys it on the rows whose scope kind is go-packages, which only the go row has.
  - id: F4
    status: open
    answer: The exempt rule is now a rule rather than a list, but files outside every kind D3 names still hold whole literals; carried as F2.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: "Settled by the added entry \"pytest-counter is a running peer; neither run waits on the other\". The writer's text edits that entry asks for, D9's pytest-counter bullet and the Open risks line, are not yet made; the entry itself states them for the fixer."
  - id: F11
    status: resolved
  - id: F12
    status: resolved
    answer: D3 now scopes the value rule to consumers that load a hub's config and names the farm server and shell guard; the shell guard half of that new text raises F1.
  - id: F13
    status: resolved
  - id: F14
    status: resolved
---

### [BLOCKING] The shell guard's read of the table breaks its closed import set

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** D3's last paragraph, changed this round, says the shell guard reads the embedded table through `internal/langtable`, and D5 builds the language part of `sourceFilePattern` from every row's shell guard extensions.
`pattern/PATTERN-leaf-packages.md:70-76` lets `internal/shellguard` import only the standard library, `internal/agentname` and `internal/gateslot`; `go list` shows exactly those today.
The record declares no change to that entry and names no route through an admitted import, so the plan as written violates a listed constraint.
All four lenses raised this independently.

### [MEDIUM] D6's scan still fails on the tree the task leaves

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** Carries F4.
The exempt rule now covers each file that implements a kind, but D3's Go kinds name only the guard step, markers, carry-over and prebuild (gate extras) and Go's toolchain and method signature checks (plan kind).
The package time budget, the Go module reads, the card tiers' build-tag reads, planparser's nested modules, verify-package, export-name and target-dir unit reads, and planglyph's reference checks hold whole `".go"` or `"go.mod"` literals, fall under no named kind and are not Scope sites D5 moves.
Run as written, D6's acceptance criterion fails unless the plan writer decides the kind of each file.

## Rejected

- The planparser has no config load to receive the table from (walkthrough F-W2): a real gap in D3's wording, but below BLOCKING, and this incremental round admits new findings only at BLOCKING; the plan writer can pass the table into the plan checks' entry points.
- D5's fixed shell guard list says `yaml` while the site holds `ya?ml` (walkthrough F-W3, bound-breaker F-c): D5 keeps the language-neutral entries fixed in their site, so the site's `ya?ml` survives; not BLOCKING, so barred this round.
- The fixer cap's `Directory.Build.` prefix and `.github` segment are in neither D2 nor D5's list (walkthrough F-W4, bound-breaker F-c): a fair gap, but not BLOCKING and so barred in this incremental round.
- D9 and Open risks still lack the arbiter entry's edits (interactions finding 3): the added entry states both edits itself and governs the record; noted in prior F10's answer, and not BLOCKING.
- Bound-breaker raised the D6 gap as BLOCKING: it is the open prior F4, and a carried finding keeps or lowers its severity, so it is carried at MEDIUM.
