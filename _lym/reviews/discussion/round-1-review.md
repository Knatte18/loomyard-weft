---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D2
    summary: No Decision defines the narrowing source that the D5 criterion requires; deriving it from D2's Files group makes .cs-only and .py-only changes trusted by Finalize's narrowed gate, where today only go is trusted
    fix: "In D2's Gate group add the field: its narrowing source, the one source extension and fixture directory over which a gate narrowed to its scope is trusted to judge a change, absent for a row whose narrowed gate is never trusted. State in D5 that only the go row sets it (`.go`, `testdata`), so `gateslot.Config.NarrowingTrusted`'s result stays false for none, dotnet and python. Keep the D5 acceptance bullet's `narrowing source` value, now defined by this field."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D5
    summary: One union of build-config names and extensions cannot reproduce both union sites, since the shell guard refuses any .mod or .sum by extension and lacks .work while fixcap names go.mod, go.sum and go.work by base name; either derivation widens or narrows a guard against D1's bound and D5's no-change claim
    fix: "In D2's Files group split the build-config facts into two lists with their readers named: the shell guard's refused extensions (go row: `go`, `mod`, `sum`; dotnet row: `cs`, `csproj`, `sln`, `props`, `targets`; python row: `py`) and the fixer cap's build-config base names and extensions (go row: `go.mod`, `go.sum`, `go.work`; dotnet row: `.csproj`, `.sln`, `.props`, `.targets`). In D5's union bullet name which list each site reads. State that `.fsproj` and `.vbproj` stay in the dotnet scope kind's code and join neither list, so `internal/shellguard/rows.go`'s `sourceFilePattern` and `internal/landingshed/fixcap.go`'s refusals keep today's sets."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D5
    summary: internal/landingshed/mergerecord.go holds a .go Go-package overlap test, not build-config names as Scope says; none of D5's three readings fits it, and D6's scan flags its literal
    fix: "Correct Scope's mergerecord entry to its Go package overlap in `computeOverlap`. In D5 name its reading: the source extensions of the rows whose gate extras kind is `go`, so the overlap keeps counting Go package directories in every hub as today, or move it behind the gate extras kind's registry in D3 so D6 exempts it. Choose one and state it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D6
    summary: D6's exempt set names only files holding a kind's registry entry, but the kind implementations in internal/dotnetimpact, internal/pythonimpact, internal/impactset and internal/loomshed/docgo.go hold extension literals, so the scan fails on the tree this task leaves
    fix: "In D6 extend the exempt rule to the packages that implement a kind, listed by package-qualified path in the test: `internal/dotnetimpact`, `internal/pythonimpact`, `internal/impactset`, and `internal/loomshed/docgo.go`, plus each file a D3 registry entry lives in. Alternatively have those packages read the literals from the row; state which. Add these packages to Scope as the adapters each scope kind names."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D2
    summary: D2's rationale that only the plan side reads test-file patterns is false; the landing's fixer cap reads the union of every language's test-file patterns through planparser.IsAnyLanguageTestFile, so setting python's patterns later changes the fixer cap in every hub
    fix: "In D2's rationale replace the premise with the readers: the plan checks read the plan's row's patterns, and the landing's fixer cap reads the plan's row's patterns for a recipe with a plan and the union of every row's patterns otherwise (`internal/loomcli/landingdeps.go`, `fixerTestFileMatcher`). Add that union reading to D5's union bullet, and state that python's patterns, when `python-plan-glyphs` sets them, join the fixer cap's union in every hub."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D5
    summary: internal/loomshed/citations.go checks a decision record's citations, which has no plan front matter, yet D5 has it read the plan's row; today it accepts .go and .cs glyph units in every hub and walks Go package directories
    fix: "In D5 move the citation check from the plan's-row bullet to the union bullet: it accepts as a glyph unit a file whose extension is a source extension of any row with a glyph alphabet, and keeps its Go package walk behind the go row's source extension and fixture directory, so a dotnet hub's record citations resolve as today."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D5
    summary: D5 lists the formatter under the plan's row through front matter, but lym loom fmt takes file paths and no plan, and D3 picks the row by the file's extension; no refusal stops two rows sharing an extension
    fix: "In D5 remove the formatter from the plan's-row bullet and add a reading by file extension: `lym loom fmt` reads the row whose source extensions hold the file's extension. In D1 add to the parser's refusals a source extension that two rows share, and add that case to the D1 refusal acceptance bullet."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D2
    summary: D2's farm block holds cache directory names and Constraints says they stay lymdirs constants the row names, but D1 lets internal/langtable import only the standard library and YAML, so no Decision says where a row's cache key maps to a lymdirs constant
    fix: "In D2 replace the farm block's cache directory names with nothing, and in D3 state that the toolchain kind's server registry entry names its cache directories by `lymdirs` constants, as `internal/farmserve`'s Go and .NET languages do today. Update the PATTERN-lym-files constraint line to match."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#D1
    summary: D1's bound says the table widens no guard, while row data now feeds the shell guard's refusal pattern, the fixer cap's build-config refusal and the narrowed-gate trust; no Decision states that bound, and a row extension is spliced into the guard's grep -E pattern with no check of its spelling
    fix: "Replace D1's Bound with: a row's file facts feed the shell guard's refused extensions, the fixer cap's build-config refusal, the fixer cap's test files and the narrowed-gate trust; a row adds refusals to the first two and never removes one a site holds fixed; only a lym release changes a row. Add to D1's refusals an extension that is not lowercase letters and digits after its dot, since it joins a regular expression, and add it to the D1 refusal acceptance bullet."
  - id: F10
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md#D9
    summary: D9 treats pytest-counter as a drafted task that stands, but the board shows it running in Weave, changing internal/gateslot, internal/gatecli including farmBar, internal/farmwire and internal/farmserve, the same packages this task re-seats; the record names no such peer conflict
    fix: "For the parent: decide the order of the two runs, either this task waits for `pytest-counter` to land and builds on its gatecli, farmwire and farmserve changes, or `pytest-counter` lands after and moves its farm and counter code onto the table. The writer then names the chosen order under Open risks and corrects D9's pytest-counter line from a draft to a running task."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D5
    summary: D5 says every plan result stays as today for dotnet and python, but today checkLanguageRecognized refuses language dotnet and python, and under D1 both resolve to rows and pass
    fix: "In D5 add the exception: a plan naming `dotnet` or `python` is accepted from now on, as D1 makes a row's name valid. Add `python` to the D1 resolution acceptance bullet as a plan that resolves with glyph checks off."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D3
    summary: D3 says every consumer receives the table as a value from its config load and none reads a package-level table, but the farm server reads its embedded table with no hub config and the shell guard's pattern is rendered at launch with no config load
    fix: "In D3's last paragraph scope the rule to consumers that load a hub's config, and name the farm server and the shell guard as readers of the embedded table through `internal/langtable`'s one load of it."
  - id: F13
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D6
    summary: D6's scan matches literals equal to an extension or name, so a literal that only contains one, such as a regex alternation or a glob, passes; the bound names only literals built at run time
    fix: "In D6's Bound add that a literal holding an extension inside a longer string, such as a pattern or glob, passes the scan and review reads such a site, or widen the scan to match a row's extension as a dot-led token inside any string literal; state which."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md#Open risks
    summary: Open risk 1 asks the parent whether a shipped row is what the operator meant, but the entry's own Open list names shipped with lym as a choice the design makes, and the Auto-mode assumptions already record the pick
    fix: "Drop Open risk 1's line; the first Auto-mode assumption keeps the pick and its reason, citing the entry's Open bullet that lists shipped with lym as one option."
---

### [BLOCKING] Narrowing source is undefined, and the obvious derivation loosens Finalize's trust

**Location:** `_lym/discussion/decision-record.md` D2 Gate group and the D5 acceptance bullet.

**Issue:** The D5 criterion asks each row to yield `narrowing source`, but no D2 group names that field.
Today only the go row carries a narrowing source (`internal/gateslot/scoper.go:109`), and `NarrowingTrusted` returns false for none, dotnet and python (`scoper.go:158-162`).
D2 gives every row source extensions and fixture directories.
If the plan writer derives trust from them, a dotnet landing over `.cs`-only changes becomes trusted at `internal/landingshed/finalize.go:1319`.
Three lenses found this.

### [BLOCKING] One build-config union cannot reproduce both the shell guard and the fixer cap

**Location:** `_lym/discussion/decision-record.md` D5 union bullet and D2 Files group.

**Issue:** The shell guard refuses by extension, including `mod` and `sum`, and has no `work` (`internal/shellguard/rows.go:311`).
The fixer cap refuses the base names `go.mod`, `go.sum` and `go.work`, plus four .NET extensions (`internal/landingshed/fixcap.go:23-26`).
Derived from names, the guard stops refusing `x.mod`, a guard widened against D1's own bound.
Derived as extensions, the guard newly refuses `.work`.
The dotnet scope's project extensions include `.fsproj` and `.vbproj` (`internal/gatecli/dotnetscope.go:139`), so a complete dotnet row widens both sites.
All four lenses found this.

### [MEDIUM] mergerecord's Go-package overlap has no reading

**Location:** `_lym/discussion/decision-record.md` Scope and D5.

**Issue:** `computeOverlap` in `internal/landingshed/mergerecord.go:115-131` builds `overlap.Packages` from `.go` paths in every hub.
Scope calls it build-config names.
The union reading would count `.cs` directories, the hub-row reading would drop the overlap in a dotnet hub, and keeping the literal fails D6.

### [MEDIUM] D6's exempt set misses the kind implementation packages

**Location:** `_lym/discussion/decision-record.md` D6.

**Issue:** `internal/dotnetimpact/derive.go`, `internal/pythonimpact/derive.go`, `internal/pythonimpact/narrow.go`, `internal/impactset/derive.go`, `internal/impactset/targets.go` and `internal/loomshed/docgo.go` hold extension literals (checked by grep).
They implement scope kinds but hold no registry entry, and neither Scope nor the exempt set names them.
So the D6 criterion's "passes on the tree this task leaves" fails.

### [MEDIUM] Test-file patterns are read by the landing too

**Location:** `_lym/discussion/decision-record.md` D2 rationale.

**Issue:** `fixerTestFileMatcher` in `internal/loomcli/landingdeps.go:788-798` uses `planparser.IsAnyLanguageTestFile` for a recipe with no plan.
That function is the union of every language's patterns.
So the premise "only the plan side reads them" is false, and D5 does not name the landing's union reading.

### [MEDIUM] The citation check has no plan row to read

**Location:** `_lym/discussion/decision-record.md` D5 plan's-row bullet.

**Issue:** `internal/loomshed/citations.go:197` accepts `.go` and `.cs` glyph units, and `:254` walks Go packages.
It checks a decision record, which has no front matter.

### [MEDIUM] The formatter's reading contradicts D3

**Location:** `_lym/discussion/decision-record.md` D5.

**Issue:** `lym loom fmt` takes file paths and no plan (`internal/loomcli/fmtverb.go:62,96-123`).
D3 picks the formatter's row by the file's extension, while D5 lists it under the plan's front matter.
No refusal stops two rows from sharing an extension.

### [MEDIUM] The farm block's cache directories cannot be lymdirs constants inside langtable

**Location:** `_lym/discussion/decision-record.md` D2 farm block and the PATTERN-lym-files constraint.

**Issue:** D1 lets `internal/langtable` import only the standard library and YAML.
Today the cache dirs are `lymdirs` constants named in `internal/farmserve`'s per-language code.
No Decision says where the row's names resolve to those constants.

### [MEDIUM] D1's "widens no guard" bound is unstated against the guards rows now feed

**Location:** `_lym/discussion/decision-record.md` D1 Bound.

**Issue:** Row file facts drive the shell guard's refusal pattern, the fixer cap and the narrowed-gate trust.
The rubric's attack-surface rule asks the Decision to say what a row can let through and what bounds it.
The shell guard builds a `grep -E` alternation (`internal/shellguard/rows.go:311`), so a row extension holding `|` or `.` would change what the pattern matches.
The parser's refusals do not cover that.

### [MEDIUM] A running peer edits the packages this task re-seats

**Location:** `_lym/discussion/decision-record.md` D9.

**Issue:** `lym board get` shows `pytest-counter` at `running · Weave · Weaver`.
Its body changes `internal/gateslot`, `internal/gatecli` including `farmBar`, `internal/farmwire` and `internal/farmserve`.
The support log's peer list predates it, and D9 calls it a draft.
Which run lands first is a design conflict with another run, which only the parent can settle.

### [LOW] D5's no-change claim misses the newly accepted plan languages

**Location:** `_lym/discussion/decision-record.md` D5.

**Issue:** `checkLanguageRecognized` (`internal/planparser/validate.go:135-143`) accepts only `""`, go, csharp and none.
D1 makes `dotnet` and `python` valid plan languages.

### [LOW] D3's value-handoff rule does not fit the farm server or the shell guard

**Location:** `_lym/discussion/decision-record.md` D3 last paragraph.

**Issue:** Neither the farm server nor the shell guard loads a hub config.
D7 already says the farm server reads its own embedded table.

### [LOW] D6's bound understates what passes the scan

**Location:** `_lym/discussion/decision-record.md` D6 Bound.

**Issue:** A pattern string such as the guard's alternation holds extensions without equalling one, so it passes.

### [LOW] Open risk 1 asks the parent a choice the entry leaves to the design

**Location:** `_lym/discussion/decision-record.md` Open risks.

**Issue:** The entry's Open list names "shipped with lym" as an option for where the descriptor lives.
That makes it a choice the writer can make, not a `decision`.
The pick and its reason already stand in Auto-mode assumptions.

## Rejected

- The per-registry coverage test of D3, one in each package that holds a registry: not a per-case test. A single test cannot import every registry without crossing the package boundaries D3 keeps, and each one covers a whole concern.
- D7's older-`lymfarm` outcome as unpinned: D7 cites `internal/farmlisten/update.go`, and the refusal exists at `internal/farmserve/dependencies.go:35`. It is lym's own code, not a tool fact.
- The interactions lens's "D2 test-file patterns × fixcap's IsTestFile: held": superseded by F5, which reads `fixerTestFileMatcher`'s union branch.
- D3's claim that a row naming only `none` and `whole` kinds needs no Go change: held for the gate, the farm route and the plan checks, apart from F1 and F4.
- D7's and D8's facts: held. They are pinned by `internal/farmlisten/update.go` and by quarry v0.4.0's `glyph/parse.go` and `internal/engine/extension.go`, which this round read.
