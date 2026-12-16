---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/localpattern_test.go#TestApplyLocalPattern
    summary: "The test's changeStore fake stands in for heddlecli.ChangeStoreAndRender, another module of this repository, and re-asserts its save-only-on-success rule and ApplyPatternChanges' routing, which breaks PATTERN-test-stand-ins."
    fix: "In internal/loomcli/localpattern.go, split applyLocalPattern: move the record read, the discussionparser.ParsePatternChanges call, the conversion to []heddleengine.PatternChange and the committed read into a pure function, such as declaredLocalPatternChanges(l *lymcwd.Location, recordPath string) (changes []heddleengine.PatternChange, committed bool, err error), and have localPatternApplier pass its result to heddlecli.ChangeStoreAndRender directly; drop the heddleStoreChanger type. In localpattern_test.go, test that pure function only: keep the rows NoRecord, NoDeclaredChange, ChangedAndAddedEntries, RemovedEntry, EntryOfTheCommittedFormSavesNothing and MalformedSection, and assert the returned changes and committed flag against literals (for example, the added bullet's suffix stripped from Rule, Remove true for removes, committed true when PATTERN.md is written). Drop the changeStore fake, the saves count and the stored-text checks: ApplyPatternChanges' routing is held by internal/heddleengine's TestApplyPatternChanges, and the real store write by internal/heddlecli's ImportPatternMovesTheCommittedEntries subtest. Unverified: that a test still fails when the errLocalPatternUnchanged no-save path breaks, since after this change none drives it."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/patterntarget.go#patternFileTarget
    summary: "The target name pattern-file is a repeated literal in heddlecli (errNoCommittedPattern, the import-pattern Long text and the set verb's Long text) while its one constant is unexported, which breaks PATTERN-code-conventions' named-constant rule."
    fix: "Rename heddleengine's patternFileTarget to the exported PatternFileTarget, with one replace_all Edit in each heddleengine file that uses it (patterntarget.go, patterntarget_test.go, render.go, store.go, target.go, targetviews.go). In internal/heddlecli/importpattern.go build errNoCommittedPattern's message and the Long text by concatenating heddleengine.PatternFileTarget in place of the literal pattern-file, and in internal/heddlecli/verbs.go replace the literal in \"An entry aimed at pattern-file holds one PATTERN entry\" the same way; that Long text is already concatenated around fileTargetHelp()."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/heddleengine/patterntarget.go#ApplyPatternChanges
    summary: "ApplyPatternChanges and ImportPatternEntries take any store entry under the slug pattern-<id> as a PATTERN entry, so a declared removes of a committed entry deletes an unrelated hub entry under that slug, a changes fails the whole landing write, and an import overwrites it."
    fix: "In ApplyPatternChanges, after s.Get(slug), treat an entry whose Targets lack the pattern-file target as not held when change.Remove is set or when the store would pass the change over (committed form, or no PATTERN entries), and return an error naming the slug and the way forward (rename or remove the hub entry with `lym heddle remove`) when the change would otherwise add an entry over it. In ImportPatternEntries, refuse with the same way forward when an entry already holds the slug and is not aimed at pattern-file, before any Set. Add one row for each case to TestApplyPatternChanges and to TestPatternEntryRefusals, building the clashing entry with entryFor(slug, text, order, claudeFileTarget)."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/localpattern.go#applyLocalPattern
    summary: "Every landing that declares a PATTERN change opens the heddle store and takes the Bolt write lock, even in a repository with only the committed form, so a busy lock or wiring failure sends the orchestrator a notice about local entries that do not exist."
    fix: "In applyLocalPattern, after reading the committed overview, also read pattern.ReadLocalOverview(l.AnchorPath(), l.WorktreePath()), and return nil without calling the store changer when the committed overview is non-empty and the local overview is nil, since then no declared change can reach the store."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/pattern/local.go#committedEntriesIn
    summary: "import-pattern copies a committed PATTERN unfaithfully: a wrapped entry, valid committed format, is refused; the background is read from pattern/<ID>.md whatever the line links to; and relative links inside a background, such as loomyard's [PATTERN-test-speed](PATTERN-test-speed.md) and ../docs/research/ links, are copied verbatim and break once inlined into PATTERN.local.md at the anchor."
    fix: "In committedEntriesIn, take the whole bullet with its continuation lines (the range findBullet returns) and join them into one line with single spaces before ParseLocalEntry; read the background from the path the line's background link names, resolved under dir, instead of pattern/<ID>.md; and rewrite each relative markdown link target in the background: a target naming PATTERN-<id>.md becomes #pattern-<id>, and any other relative target is rebased onto the anchor by joining it under the pattern directory (path.Join(patternDirName, target)). Add rows to TestCommittedEntries for a wrapped entry and for a background holding both kinds of link."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/darn/darn-fragment-make-change.md:60
    summary: "Both darn make-change fragments tell an agent with no parent to name a local entry's change in the change description, but no code reads it there and nothing tells the operator to write it, so the change is silently lost."
    fix: "In contracts/stencils/darn/darn-fragment-make-change.md and contracts/stencils/darn/darn-fragment-make-change-gated.md, extend \"and with no parent name it in the change description\" to say the description gives the entry's new text for the operator to write with `lym heddle set` once the task has landed."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/raddlecontext.go:38
    summary: "raddleBoardContext now answers LivePattern from both forms, but its doc, raddleparser's BoardContext doc, the pattern-cluster-unknown refusal text and the raddle agent stencil still say PATTERN.md alone, against the updated raddle-proposal-spec."
    fix: "Reword the LivePattern line of raddleBoardContext's doc (internal/loomcli/raddlecontext.go:38-39) to say it answers from the committed and local PATTERN overviews; reword internal/raddleparser/check.go:138 the same way; change the refusal at internal/raddleparser/check.go:364 from \"which PATTERN.md does not hold\" to \"which neither PATTERN.md nor PATTERN.local.md holds\"; and in contracts/stencils/raddle/raddle-template-agent.md:139 change \"a live `PATTERN.md` entry\" to \"a live entry of `PATTERN.md` or `PATTERN.local.md`\"."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-heddle-instructions.md:28
    summary: "The background's list of the paths that render heddle's file targets names `lym heddle set` and `remove` but not the two new writers that render into every live worktree after a save, `lym heddle import-pattern` and the landing's write."
    fix: "In pattern/PATTERN-heddle-instructions.md lines 28-29, extend \"`lym heddle set` and `remove`, which render into every live worktree of the hub after a save\" to name `import-pattern` and a run's landing write of its local PATTERN changes beside them."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: internal/heddlecli/cli_integration_test.go#TestHeddleCLI
    summary: "The ImportPatternMovesTheCommittedEntries subtest pins the whole rendered PATTERN.local.md text, the format TestPatternFileRender in internal/heddleengine already pins, so a format change breaks two tests for one behaviour."
    fix: "In the ImportPatternMovesTheCommittedEntries subtest, drop the exact comparison against the const want; keep the imported IDs, the git status exclusion check, and the check that the changed rule is rendered after changeStoreAndRender. Unverified: that the subtest still fails when the import drops an entry's topic or background, which only TestPatternFileRender and TestCommittedEntries then hold."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:57
    summary: "The change description says the new tests compile and vet but had not been run, a claim that becomes the landing message and that the verify gate's run makes stale."
    fix: "In _lym/landing/summary.md, replace \"They compile and vet cleanly, but had not been run when this description was written.\" with the result of the verify gate on this branch, or drop the sentence."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/pattern/pattern.go:28
    summary: "The overviewMarker comment still says the judge's and fixer's stencils point at PATTERN.md, while they and Directive's doc now name both forms."
    fix: "In internal/pattern/pattern.go:28, change \"and point at PATTERN.md instead\" to \"and point at PATTERN's files instead\"."
  - id: F12
    severity: NIT
    class: consistency
    origin: handler
    location: internal/heddlecli/cli.go#ChangeStoreAndRender
    summary: "ChangeStoreAndRender's doc comment is written in terms of another symbol (\"applies change as ChangeStore does\"), which scribe's self-contained comment rule forbids."
    fix: "In internal/heddlecli/cli.go, replace \"ChangeStoreAndRender applies change as ChangeStore does.\" with \"ChangeStoreAndRender applies change to the repository store of the hub cwd lies in and saves it under the Bolt write lock; a refused change saves nothing and is returned.\""
---

### [BLOCKING] Landing write test stands in for heddlecli

**Location:** `internal/loomcli/localpattern_test.go#TestApplyLocalPattern`

**Issue:** `changeStore` replaces `heddlecli.ChangeStoreAndRender`, which another module fills in production.
It copies that module's rule of saving only when the change succeeds, and `wantSaves` asserts the copy.
PATTERN-test-stand-ins: "A test that crosses into another module drives the real module."
The store rows also repeat what `TestApplyPatternChanges` already pins in heddleengine.

### [BLOCKING] Target name `pattern-file` repeated as a literal

**Location:** `internal/heddleengine/patterntarget.go#patternFileTarget`

**Issue:** `importpattern.go` (`errNoCommittedPattern`, the `Long` text) and `verbs.go` (the `set` help) spell `pattern-file` by hand, while the one constant is unexported.
PATTERN-code-conventions: "one named constant, declared once and referenced everywhere, never a repeated literal".

### [MEDIUM] PATTERN writes take over a non-PATTERN entry under the same slug

**Location:** `internal/heddleengine/patterntarget.go#ApplyPatternChanges`

**Issue:** `s.Get(patternSlug(id))` never checks the held entry's targets.
A hub entry aimed at `claude-file` under the slug `pattern-x` is deleted when a landing declares `removes` for a committed `PATTERN-x`.
A `changes` of that ID fails `ParseLocalEntry`, so the whole landing write becomes a notice.
`ImportPatternEntries` overwrites the entry through `Set`.

### [LOW] Committed-only landings open the heddle store

**Location:** `internal/loomcli/localpattern.go#applyLocalPattern`

**Issue:** When the worktree commits `PATTERN.md` and holds no `PATTERN.local.md`, no declared change can reach the store.
The landing still wires heddle and waits on the Bolt write lock.
A failure there sends a notice saying local entries were not written, when there are none.

### [LOW] Import of a committed PATTERN loses wrapped entries and links

**Location:** `internal/pattern/local.go#committedEntriesIn`

**Issue:** `findBullet` reads continuation lines as part of a committed bullet, so a wrapped entry is valid committed format, yet the import refuses it.
The background path is fixed at `pattern/<ID>.md`, whatever the line links to.
Four of loomyard's own background files hold relative links, such as `[PATTERN-test-speed](PATTERN-test-speed.md)` and `../docs/research/no-fake-other-modules.md`.
These are copied verbatim, so they point nowhere once inlined into `PATTERN.local.md` at the anchor.

### [LOW] Darn's route for a parentless local change reaches no writer

**Location:** `contracts/stencils/darn/darn-fragment-make-change.md:60`

**Issue:** Finalize reads only the decision record.
A change named only in the change description is never written, and the stencil does not tell the operator to write it.

### [LOW] Raddle's live-entry docs and refusal still name PATTERN.md alone

**Location:** `internal/loomcli/raddlecontext.go:38`

**Issue:** `LivePattern` now reads `pattern.ReadRules`, and `raddle-proposal-spec.md` says so.
`raddleBoardContext`'s doc, `BoardContext`'s doc, the `pattern-cluster-unknown` refusal and `raddle-template-agent.md:139` still say `PATTERN.md`.

### [LOW] Heddle background omits the new render paths

**Location:** `pattern/PATTERN-heddle-instructions.md:28`

**Issue:** The list of writers that render into every live worktree after a save names only `set` and `remove`.
The diff adds `import-pattern` and the landing write.

### [LOW] Rendered-file format pinned twice

**Location:** `internal/heddlecli/cli_integration_test.go#TestHeddleCLI`

**Issue:** The heddlecli subtest compares the whole rendered file.
`TestPatternFileRender` pins that same text in heddleengine, which owns the render.
The subtest's own behaviours are the import, the exclusion and the write path.

### [LOW] Change description says the tests were never run

**Location:** `_lym/landing/summary.md:57`

**Issue:** The sentence becomes part of the landing message and goes stale as soon as the verify gate runs the tests.

### [NIT] overviewMarker comment names PATTERN.md alone

**Location:** `internal/pattern/pattern.go:28`

**Issue:** The judge and fixer stencils now point at both files, and `Directive`'s doc says "PATTERN's files".

### [NIT] ChangeStoreAndRender's doc leans on ChangeStore

**Location:** `internal/heddlecli/cli.go#ChangeStoreAndRender`

**Issue:** The opening line describes the function only in terms of `ChangeStore`.

## Rejected

- code-scope's finding 1 (MEDIUM decision, loomyard's own PATTERN not moved): the Goal lists the move "by script" under its open questions for the Discussion, not as a change this task must make. The diff answers it with `lym heddle import-pattern`. Running the verb writes the hub-wide store, and removing loomyard's committed files is a separate repository change, so neither is required of this diff.
- Handler candidate, blast radius `pattern`: the diff's heddle changes branch only on the `pattern-file` target (`fileText`, `Set`'s size check, `validatePatternEntry`), and the prompts it can break all come through `internal/pattern`'s `Directive`. One word naming that module covers what can break.
