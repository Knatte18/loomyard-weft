```yaml
lens: interactions
outcome: reported
```

Task: interactions-lens fork review of the language-as-config discussion record, round 2.

**Pairs checked**
- D1 extension-spelling refusal × D2 shell-guard lists (joined into `grep -E`): held.
- D1 "source extension two rows share" refusal × D3/D5 fmt row-by-extension reading: held.
- D1 glyph-name uniqueness × D8 quarry alphabet names: held.
- D1 plan `language` resolution (row or glyph name, absent = go) × D5 `fixerTestFileMatcher` reading (plan's row, unparsed = none): held.
- D1 Bound (rows add refusals, release-only change) × D2's two build-config lists: held as stated.
- D1/D3 shell guard reads the table × PATTERN-leaf-packages' `internal/shellguard` import set: **broken**.
- D2 narrowing source × D5 "only go sets it" × `NarrowingTrusted`/Finalize: held.
- D2 test-file patterns in plan group × D5 fixer-cap union (python none until `python-plan-glyphs`): held.
- D2 farm `none` → go's block × D7 "farm languages are rows owning a block" × D7 acceptance: held.
- D3 kind registries × D6 exempt rule ("implements a kind") × D6 "passes on the tree this task leaves": **broken**.
- D3 "consumers that load a hub's config get the table as a value" × D5 every-hub union sites (fixcap, `computeOverlap`, citations, docgo): held in effect. These sites belong to neither of D3's two named reader classes. That is a gap in the wording, not a contradiction.
- D3 fmt refusal wording × D5 "every result stays as today": held, since fmt is outside D5's listed result families.
- D4 tier keys × D1 acceptance (counter key is an unknown row key) × D9 pytest-counter: held.
- D5 citation check (rows with a glyph alphabet) × D8 python with no alphabet yet: held.
- D5 docgo "same extensions" × D6 whole-literal scan (`"doc.go"`, `"_test.go"` pass): held.
- D5 shell-guard python launch exemption × D2 python row `.py`: held.
- D7 embedded table × D3 farm server reading the embedded load: held.
- D9 pytest-counter bullet and Open risks × Added after Discussion (arbiter) entry: **broken**.
- D10 removes scoper table × D1 `gate.scoper` keeps key and values × Notes' `gateslot.Config` methods: held.
- Constraint PATTERN-test-only-code × D3 value passing: held.

**Findings**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md#D3`, last paragraph (changed hunk). The shell guard cannot read the table the way D3 says without breaking PATTERN-leaf-packages.
   - D3 says the shell guard "read[s] the embedded table through the one load of it in `internal/langtable` (new)". D1 Bound and D5 have `sourceFilePattern`'s language part built from every row's shell-guard extensions.
   - `pattern/PATTERN-leaf-packages.md:70-76` closes `internal/shellguard`'s imports to the standard library, `internal/agentname` and `internal/gateslot`. `go list` confirms that is all it imports today.
   - The record declares no PATTERN-leaf-packages change and routes nothing through `gateslot`.
   - Fix: either declare a PATTERN-leaf-packages change admitting `internal/langtable` to shellguard's set, with its reason, or state that shellguard reads the rows' extensions through `gateslot`, which it already imports.

2. **MEDIUM, design, carries F4.** Location: `_lym/discussion/decision-record.md#D6`. D6 claims the scan "passes on the tree this task leaves", but several files with whole literals implement no kind D3 names and are outside Scope.
   - Files outside the exempt set that hold whole literals equal to a row value:
     - `internal/gatecli/budget.go:448,464`: `".go"`, in the package time budget.
     - `internal/gatecli/gomodule.go:58,80`: `".go"`.
     - `internal/gatecli/tierrun.go:994`: `"go.mod"`, in `modulePathOf`.
     - `internal/gatecli/cardtiers.go:62`: `".go"`.
     - `internal/planparser/nestedmodules.go:16`: `"go.mod"`.
     - `internal/planparser/verifypackage.go:162`, `targetdirs.go:147,407`, `exportname.go:31`: `".go"`.
     - `internal/planglyph/buildenv.go`, `callercoverage.go:67`, `deleteorder.go:46,58,416`, `typesload.go:175`: `".go"` and `"go.mod"`.
   - D3's gate-extras kind covers only "the guard step, `//lym:only` markers, green carry-over and the tmux prebuild". Its plan kind `go` covers only "Go's toolchain checks and method signature check".
   - None of these files is an exempt-listed Go tool. D5 does not require them to move, because only Scope sites move.
   - Taken together, D3's kind coverage, D5's site list and D6's exempt rule make D6's acceptance criterion fail on the tree the task leaves. The other way out is for the plan writer to invent which kind each file belongs to.
   - Fix: state in D3 which kind owns each of these Go-module behaviours (gate extras `go` for budget, module reads and card tiers; plan kind `go` for nested modules, verify-package, target dirs and the reference checks), or list them in D6's exempt set as Go tooling.

3. **MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md#D9` and `#Open risks`. The arbiter's added entry tells the writer to correct two places, and neither has been done.
   - The entry "pytest-counter is a running peer; neither run waits on the other" tells the writer to:
     - replace D9's pytest-counter bullet with "pytest-counter runs on, its counter joining the tier-level set of D4";
     - add an Open risk saying both runs change `internal/gateslot`, `internal/gatecli`, `internal/farmwire` and `internal/farmserve`, so whichever lands second merges onto the other's lines.
   - D9 still reads "`pytest-counter` stands, its counter joining the tier-level set of D4" (decision-record.md:159). It still treats pytest-counter as a draft among "the drafted python tasks" (157). Open risks (204) lacks the merge line.
   - So D9 contradicts the added entry.
   - Fix: apply the added entry's two edits.

Tool calls: none. The inherited context held every file and line cited. No throwaway repository was created.
