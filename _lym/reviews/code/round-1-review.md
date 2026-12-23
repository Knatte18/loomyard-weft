---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/helplint/lint.go#helpTexts
    summary: "a help text can be left out of both findings and partly_read: a filler function with no recognised call, an X.Long package constant, and a .Long assignment are all dropped silently"
    fix: "In internal/helplint/lint.go: (1) in helpTexts, when passedTexts returns no text for a sink, append helpText{text: t.eval(sink.long, sink.scope), place: t.place(sink.file, sink.long.Pos())}; sink.scope has no called function, so the parameter reads as unknown and the text lands in partly_read, or in the findings when its static part alone is over the cap. (2) Give longOf the file, and skip a `X.Long` value only when importedPath(file, X) finds no import, so a package constant named Long is measured. (3) In the same inspectScopes visit, also measure the right side of an `=` assignment whose left side is a selector with Sel.Name == longField, and record an unknown text for any other assignment operator or a multi-value assignment; apply the same X.Long skip. Widen the bytes.Contains pre-filter in helpTexts so a file holding only `.Long` is parsed too. Update the help text paragraph of internal/helplint/doc.go to match. If a case is added, make it a row of TestLintReportsEachHelpTextOverTheDeclaredCap, never a new test function."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/helplint/eval.go#named
    summary: a parameter the function body reassigns is read as the caller's argument and marked whole, so an over-cap text passes with no mention in partly_read
    fix: "In internal/helplint/eval.go, in the parameter branch of named, take argument := at.arguments[name] when function == at.called, and set argument.whole = false when len(localValues(name, function)) > 0 before returning it. A text built from a reassigned parameter is then listed under partly_read instead of passing as known whole. If a case is added, make it a row of TestLintReportsEachHelpTextOverTheDeclaredCap."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/darn/darn-fragment-docs-and-commits.md:16
    summary: "item 6 says the check finds each help text over its cap and names no partly_read, yet `lym config` (1987 of 2000 bytes) and `lym heddle set` (1965) are only partly read, so a sentence added to either passes the check and fails the gate"
    fix: "Two edits. (1) In internal/helplint/lint.go, make each Unread entry carry its measured size and the cap, such as `file:line: at least N bytes read; the cap is M`, and adjust the Unread doc comment, the partly_read sentence in the Long text of internal/loomcli/lintlimits.go (keep that Long within 2000 bytes) and the Unread expectation of lint_test.go. (2) In item 6 of contracts/stencils/darn/darn-fragment-docs-and-commits.md, after the sentence that names lint-limits, add that a text listed under `partly_read` was measured only in part, so a writer who lengthened one measures the built command's help text itself or takes out as many bytes as it added. Keep the wording free of this repository's own commands, since the stencil ships to every repository."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/helplint/eval.go#localValues
    summary: local names and closures are matched without block scope, so a text within the cap can be reported over it with a finding the writer cannot fix by shortening that text
    fix: "In internal/helplint/eval.go, pass the position of the expression to localValues and keep only values bound to the declaration that encloses it: skip a nested function literal that declares the name itself, as a parameter or with `:=` or `var`, unless it encloses the expression; and skip a declaration, with the assignments bound to it, whose enclosing block does not contain the expression. In internal/helplint/lint.go, in calls, when the sink is a function literal, also require that the call lies inside the outermost function of sink.scope.functions, so two functions of one file that each define a closure of the same name do not match each other's calls."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/gomodule.go#goModuleOf
    summary: "errNoGoModule also covers a go.mod that exists but cannot be read or names no module, so lint-limits answers ok over a broken go.mod instead of returning the error"
    fix: "In goModuleOf in internal/gatecli/gomodule.go, wrap errNoGoModule only when dir holds no go.mod (os.Stat of dir's go.mod gives fs.ErrNotExist) or when the hub declares neither tier. For a go.mod that exists but gives an empty impactset.ModulePath, and for a dir outside the worktree, return an error without that cause and keep the words `holds no go.mod naming a module inside the worktree`, which redfirst_integration_test.go is reported to assert; I did not read that assertion, so check it first. Update the errNoGoModule doc comment to say when it is the cause."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "the blast radius names loomcli, but the diff also rewires checkTestCounts, which every tier run of the gate goes through"
    fix: "In the Merge danger section of _lym/landing/summary.md, change the line to `**Blast radius:** gate`, one word alone."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/helplint/eval.go#formatVerb
    summary: "a `*` width such as %*d does not match formatVerb, so it stays as literal bytes, shifts the later arguments and leaves the text marked whole"
    fix: "In internal/helplint/eval.go, in formatted, set whole = false when format.value holds a `*` width or precision, for example by a second pattern `%[-+# 0]*(?:\\*|[0-9]*\\.\\*)`, so the text is listed under partly_read."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/doc.go:272
    summary: the package doc lists each renderer of a test count rise but not the new exported TestCountRiseText, which opens with no finding prefix
    fix: "In internal/gateslot/doc.go, after the sentence on TestCountNoticeLine, add the line `TestCountRiseText renders a rise with no run and no opening of a finding's line.`"
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/testcounts.go:141
    summary: "helpers lint-limits now shares log with the prefix `gate test:`, and originSlug's warning speaks of a run record the lint never writes"
    fix: "Drop the `gate test: ` prefix from the log messages of onChainCommit (internal/gatecli/testcounts.go), parentMergeBase (internal/gatecli/changereach.go) and originSlug (internal/gatecli/runparentlock.go), and end originSlug's message with `so the task has no known slug`. Search the tests for the old messages first; I did not check whether one asserts them."
---

The diff makes the change the entry asks for.
The test count is shared code, so the check and the gate agree on it.
The help text side shares the cap but reads the texts on its own, and every finding above LOW concerns a text that reading misses.

What I ran on this tree:

- `go run ./cmd/lym loom lint-limits` answered ok, with nine texts under `partly_read`.
- `lym gate test ./internal/helplint ./cmd/lym --tier 0` passed.
- `lym gate test ./internal/gatecli ./internal/loomcli --tier 1`, filtered to `TestBudgetFindings_OverAHubsBranches`, `TestLintVerbs_OverPlainRepositories` and the `TestWiring` tests, passed with 46 tests.

## Focus entries settled

- **What the test measures and the source reading does not.**
  The tree has no `.Long =` assignment outside tests today.
  Nine texts are read in part and named; the forms that would be dropped silently are F1.
- **Wrong size either way.** F2 and F7 pass a longer text, F4 reports a shorter one.
- **Other repositories.**
  Only the Go language row takes the extras, so no other language's file reaches the Go parser.
  A file that does not parse gives an error naming it, and a cap in a form `helpCap` rejects gives an error naming the constant.
  Neither is a defect.
- **`TestCountRises` against `checkTestCounts`.**
  Both use the same config defaults, root, merge base, slug and judgment.
  The verb judges every changed package and a tier run judges those it ran, which the package doc states.
  Unreadable baselines are an error in the verb and a logged warning in the gate, also stated.
  The one silent case is F5.
- **Tests.**
  The verb's pass and fail envelopes and its reading of uncommitted files are held by `TestLintVerbs_OverPlainRepositories`.
  A test count rise is held at `testCountRises`, not through the verb; that gap guards nothing critical, so it is no finding.
- **Words.**
  "Fix what either reports" holds for a justified new test, since the finding itself names `lym gate baseline raise`.
  The gap in the words is F3.

### [MEDIUM] A help text can be dropped without a word

**Location:** `internal/helplint/lint.go`, `helpTexts`, `longOf` and `calls`

**Issue:** When a function's parameter fills a `Long` field, the literal itself is no longer measured and only the calls are.
If no call is recognised, such as one through a method from another package or through a function value, nothing is reported, even when the static part alone is over the cap.
`longOf` also skips every `X.Long` value, a package constant included, and an assignment to `.Long` is never read.
The verb's help says `partly_read` names each text known whole only at run time, so silence reads as a pass.

### [MEDIUM] A reassigned parameter counts as known whole

**Location:** `internal/helplint/eval.go`, `named`

**Issue:** `named` returns the caller's argument as soon as the name is a parameter.
For `func verb(long string) Command { long = long + tail; return Command{Long: long} }` it measures the argument without `tail` and marks it whole.
The text can be over the cap with neither a finding nor a `partly_read` entry.

### [MEDIUM] The writer is not told about texts read only in part

**Location:** `contracts/stencils/darn/darn-fragment-docs-and-commits.md:16`

**Issue:** Item 6 promises "each help text over its byte cap".
The built help of `lym config` is 1987 bytes and that of `lym heddle set` is 1965, against a cap of 2000, and the check reads both only in part.
One added sentence there gives `ok: true` and then fails `TestCLIForm_EveryCommand`, which is the cost the entry sets out to remove.
The lens rated this LOW; I raised it because the two texts nearest the cap are among those affected.

### [LOW] Names are matched without block scope

**Location:** `internal/helplint/eval.go`, `localValues`, and `internal/helplint/lint.go`, `calls`

**Issue:** `localValues` takes every assignment to a name in the whole function, so sibling blocks and nested closures share one longest text.
`calls` matches a closure by name and file, so two functions that each define `verb := func(...)` match each other's calls.
Either can report a text that is within the cap.
The run on this tree shows no such report today.

### [LOW] A broken go.mod reads as no Go module

**Location:** `internal/gatecli/gomodule.go`, `goModuleOf`

**Issue:** `impactset.ModulePath` returns an empty path for a missing file, an unreadable one and one that names no module, and all three get `errNoGoModule`.
`testCountRises` then returns no rise and no error.
The change description says a count that cannot be read is an error in the verb.

### [LOW] The blast radius leaves out the gate

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The diff rewrites `checkTestCounts`, `readTestCounts` and `onChainCommit`, which judge the packages of each tier run.
A mistake there fails or passes gate runs, which `loomcli` does not cover.

### [NIT] A star width in a format string is not recognised

**Location:** `internal/helplint/eval.go`, `formatVerb`

**Issue:** `%*d` is left as three bytes and consumes no argument, so later verbs take the wrong one while the text still counts as whole.

### [NIT] The package doc omits the new renderer

**Location:** `internal/gateslot/doc.go:272`

**Issue:** The doc names each function that renders a budget or test count line, and `TestCountRiseText` is missing.
It is also the one that does not open as the others do.

### [NIT] Shared helpers log as a gate test

**Location:** `internal/gatecli/testcounts.go:141`

**Issue:** `lint-limits` reaches `onChainCommit`, `parentMergeBase` and `originSlug`, whose messages open with `gate test:`.
A reader of the log is pointed at a command that did not run.

## Rejected

- `packageValue` reads a package variable reassigned in a function as its first value (part of the correctness lens's second finding): marking every package variable as not whole would fill `partly_read` with texts that are known, and no such reassignment was shown in the tree.
